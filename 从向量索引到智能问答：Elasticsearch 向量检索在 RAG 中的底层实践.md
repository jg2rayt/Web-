# 从向量索引到智能问答：Elasticsearch 向量检索在 RAG 中的底层实践.md
## 一、前言：为什么要深挖ES向量检索底层
RAG 项目落地时，很多开发者会把注意力集中在 Embedding 模型、Prompt 工程与大模型生成环节，却容易忽略检索底座。检索层是RAG的第一道关卡，召回质量直接决定最终问答效果。

Elasticsearch 在8.x版本正式将`dense_vector`向量类型作为稳定能力，不再只是实验特性。它并非简单外挂向量能力，而是把向量索引嵌入ES原有分片、查询、过滤架构中。很多人只调用`knn`接口做向量查询，但不清楚向量索引底层存储结构、相似度计算逻辑，遇到查询延迟突增、召回不准、内存OOM等问题时难以定位。

本文从**向量索引底层原理**出发，完整串联：向量存储构建 → knn检索执行流程 → 与ES原生查询引擎融合 → 在RAG链路里的工程适配，同时拆解底层限制与调优手段。

## 二、Elasticsearch dense_vector 底层索引原理
### 2.1 dense_vector 两种索引模式
创建`dense_vector`字段时`index`参数决定底层实现，这是最核心的底层区分：
1. **`index: false`（不构建向量索引）**
向量直接以数值数组形式存储在文档中，没有向量索引结构。检索时执行**暴力全扫描（brute-force）**：遍历所有满足过滤条件的文档向量，逐个计算相似度。
- 优点：结果精确，无召回损失；
- 缺点：数据量大时CPU开销爆炸，只适合小数据集（几千以内），**生产RAG绝对不推荐**。

2. **`index: true`（开启向量索引）**
ES底层使用**HNSW（Hierarchical Navigable Small Worlds，层次导航小世界图）** 向量索引，也是目前工业界最主流的近似最近邻索引算法。
> HNSW本质是多层有向图：高层是稀疏图，用于快速粗定位；底层是稠密近邻图，做精细搜索。查询时从顶层入口点快速下降，在底层图中贪心遍历候选邻居，在检索速度与召回率之间做权衡，返回近似TopK结果。

> ⚠️ ES向量索引一个关键底层特性：**HNSW索引构建在分片内**。ES每个分片独立维护一套HNSW图，跨分片检索时，每个分片单独执行knn查询，再由协调节点合并多路TopK结果。这会带来分片相关的性能与召回偏差问题。

### 2.2 similarity 相似度底层计算
ES支持三种相似度函数，RAG知识库场景优先选`cosine`：
- `cosine`：余弦相似度，衡量向量方向夹角，不受向量模长影响。Embedding模型输出向量通常适合余弦；部分Embedding会做归一化，此时余弦等价于内积。
- `dot_product`：点积，要求向量必须预先归一化，计算更快。
- `l2_norm`：欧氏距离，适合图像类向量，文本Embedding场景很少使用。

> 底层细节：HNSW索引构建时，相似度函数就已经确定，**创建mapping之后不可修改**，一旦选错只能重建索引。

### 2.3 HNSW 底层参数：影响召回与性能
ES暴露HNSW核心参数在`index_options`，很多RAG项目直接使用默认值，在大数据量下效果很差：
- `m`：每个向量在图中最多连接邻居数；越大索引构建越慢、占用内存越高，检索召回越好。默认16。
- `ef_construction`：构建索引时候选邻居数量；越大建索引耗时越长，图质量越高。默认100。
- `ef_search`：查询阶段探索候选节点数量；**查询时生效**。ef_search越大，召回越高，查询延迟越高。

```json
PUT /rag_vector_demo
{
  "mappings": {
    "properties": {
      "content_vector": {
        "type": "dense_vector",
        "dims": 768,
        "index": true,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 24,
          "ef_construction": 150
        }
      }
    }
  }
}
```
> 查询时通过`knn.ef_search`动态控制检索候选数，不需要重建索引，是RAG调优常用手段。

## 三、ES knn检索底层执行流程
当一条knn向量检索请求到达ES，完整执行链路：
1. **协调节点接收请求**，解析query_vector、k、num_candidates、过滤条件；
2. **路由**：根据文档路由规则，定位涉及的分片；
3. **分片内执行**：
    - 如果带`filter`过滤条件：先执行过滤（布尔查询）筛选出符合条件文档集合，再在该集合对应的向量图上做HNSW检索；
    - 无过滤：直接在分片HNSW图中执行近似检索，获取`num_candidates`个候选向量；
4. 分片返回本地Top候选集给协调节点；
5. **协调节点归并排序**：收集所有分片候选结果，全局排序，截取最终请求的TopK；
6. 根据`_source`配置读取文档原始字段，返回给调用方。

> 重点理解`num_candidates`：
> 每个分片返回num_candidates条候选，协调节点再汇总选出全局TopK。
> 例如：3个分片，num_candidates=50，每个分片返回50条，协调节点汇总150条再选出最终Top10。
> num_candidates过小，跨分片召回丢失；设置过大，分片之间传输数据量上升，CPU、内存开销上涨。

## 四、向量检索与ES原有查询引擎融合（RAG混合检索底层）
ES的强大之处，是向量检索不是独立孤岛，可以和原有Boolean、Filter、Match（BM25）组合，这也是RAG混合检索的基础。

ES8提供两种混合检索实现模式，底层机制完全不同：
### 模式1：单请求内同时执行knn + query（原生复合查询）
```json
GET /rag_vector_demo/_search
{
  "knn": {
    "field": "content_vector",
    "query_vector": [],
    "k": 10,
    "num_candidates": 50
  },
  "query": {
    "match": {"content": "服务宕机排查方案"}
  }
}
```
底层逻辑：knn检索和match检索各自独立计算分数，最终使用ES内部的分数合并逻辑。
> 缺点：BM25分数和向量相似度分数量纲不一致，原生合并分数很难调优，**不适合生产RAG混合检索**。

### 模式2：两次独立查询，业务层RRF融合（推荐生产RAG方案）
- 查询1：BM25关键词检索，获取文档排名列表；
- 查询2：KNN向量检索，获取语义排名列表；
- 业务代码拿到两组结果，基于文档ID，使用RRF倒数排名融合算法，只依赖排名，不依赖原始分数。

底层优势：两路检索可独立控制召回数量、独立添加过滤条件、单独做超时控制；方便后续接入重排模型，是企业RAG主流方案。

**权限过滤底层注意点**
在RAG企业知识库中，部门、角色权限过滤是刚需。
`knn`支持`filter`参数，底层是**先过滤，再向量检索**。
> 好处：直接裁剪向量候选空间，减少HNSW检索计算量；
> 风险：如果过滤后分片内向量数量极少，HNSW图结构被破坏，召回精度会明显下降。这是很多私有知识库踩坑点。

## 五、向量索引在RAG链路中的工程落地细节
完整RAG链路：文档解析 → 文本分块 → Embedding编码 → ES向量索引构建 → knn/BM25检索 → 结果融合 → 重排 → LLM问答。
向量索引处于中间核心环节，每一步都会反向影响索引质量：

### 5.1 文档分块如何影响向量索引
HNSW图记录的是每个chunk向量之间的邻近关系。
- chunk过大：向量语义混杂，一个向量里面包含多个主题，检索时容易引入噪声；
- chunk过小：向量语义碎片化，单一向量信息不足，虽然向量相似度高，但送入LLM缺少上下文；
- 分块重叠overlap：避免语义边界被截断，保证跨段落知识点可以被召回。

> 底层本质：**向量表达的是Chunk的语义，不是整篇文档**。分块策略决定向量空间分布，直接决定HNSW图检索效果。

### 5.2 向量写入与索引构建底层行为
文档写入ES时，向量并不会立刻构建进HNSW图：
1. 新文档写入Lucene内存段；
2. 段合并（segment merge）的时候，才会构建HNSW向量索引；
3. 段合并是ES重量级操作，大量批量写入向量时，段合并会带来CPU尖峰，引发查询抖动。

👉 RAG知识库增量更新优化：
批量导入知识库时，可以临时调整段合并策略；增量少量更新场景，尽量控制写入速率，避免大量小段频繁触发合并重建HNSW图。删除文档不会立刻清理HNSW图中的节点，段合并阶段才会清理失效向量，大量删除向量会放大段合并开销。

## 六、底层资源开销与性能瓶颈分析
向量检索相比普通文本BM25查询，资源消耗模型完全不一样：
1. **内存占用**
HNSW图结构会占用大量堆外内存。向量维度越高、m参数越大，内存占用越高。768维向量，千万级向量内存开销会非常可观。内存不足会导致频繁GC、OOM，是ES向量检索最常见故障。
> 生产建议：向量节点专门做节点角色分离，不承担主节点、不承担普通日志写入。

2. **CPU开销**
HNSW图遍历、向量相似度计算、段合并构建向量索引，全部是CPU密集操作。向量查询并发高时，CPU会成为瓶颈。

3. **分片带来的召回偏差**
HNSW图只在分片内部。如果向量数据分布不均匀，某个分片向量很少，会导致该分片召回结果偏少，全局TopK失真。
> 解决：向量文档尽量均匀路由，避免按部门ID等字段路由导致数据倾斜。

## 七、底层踩坑清单（RAG实践高频问题）
1. **向量召回结果不稳定，相同query两次返回结果不一样**
原因：HNSW是近似检索，本身存在随机性；分片数据分布、ef_search参数都会影响。
优化：适当调高ef_search，换取稳定召回。

2. **大量新增文档后，查询延迟突然飙升**
原因：段合并触发HNSW重建，CPU打满。
优化：批量导入错峰执行，控制写入吞吐，合理调整merge策略。

3. **filter过滤后召回效果断崖下跌**
底层：过滤后向量集合变少，HNSW图可遍历节点不足，近似检索质量下降。
优化：架构层面，尽量预先做文档标签归类，减少检索时强过滤；或者拆分子索引。

4. **向量维度随意设置，内存溢出**
底层：dims每增加一维，存储和计算线性增长。优先选用768维Embedding，不要盲目上1024、1536等高维向量。

5. **重建向量索引成本极高**
mapping一旦定义向量维度、similarity、hnsw参数，不能修改，变更必须重建索引，迁移全部向量。前期原型阶段就要确定Embedding模型与向量参数。

## 八、ES向量检索RAG方案适用边界
从底层原理可以看清它的能力边界：
✅ 适合：几十万～几百万向量规模的企业私有知识库，混合检索、需要权限过滤，希望复用ES运维生态，不想额外引入专用向量库。
❌ 不适合：亿级超大向量场景，专用向量数据库（如Milvus、Qdrant）底层针对海量向量图检索做了更多优化，分片、内存管理更友好。

## 九、总结
Elasticsearch向量检索不是简单在ES上加一个向量查询API，而是基于HNSW图结构嵌入Lucene引擎。向量索引的构建逻辑、分片机制、相似度计算、段合并行为，都会传导到上层RAG问答效果。

很多RAG项目只做应用层开发，忽略检索底座底层原理，上线后遇到召回不稳定、查询慢、资源不可控等问题。掌握向量索引底层，才能针对性调优HNSW参数、分块策略、分片规划、写入节奏，把ES向量检索能力真正落地为稳定的企业智能问答RAG系统。


https://www.lediaocha.com/r/5owgry
https://www.lediaocha.com/r/xor1pq
https://www.lediaocha.com/r/pw6r5o
https://www.lediaocha.com/r/mpmvx5
https://www.lediaocha.com/r/oxov1m
https://www.lediaocha.com/r/97lqzo
https://www.lediaocha.com/r/2gpxz8
https://www.lediaocha.com/r/gp5nw0
https://www.lediaocha.com/r/vx186k
https://www.lediaocha.com/r/z98pk4
https://www.lediaocha.com/r/4wmknr
https://www.lediaocha.com/r/nqw4g9
https://www.lediaocha.com/r/5owgqy
https://www.lediaocha.com/r/xor1lq
https://www.lediaocha.com/r/pw6rvo
https://www.lediaocha.com/r/mpmvk5
https://www.lediaocha.com/r/pw6r2x
https://www.lediaocha.com/r/mpmv69
https://www.lediaocha.com/r/oxovlq
https://www.lediaocha.com/r/97lq5e
https://www.lediaocha.com/r/2gpx5k
https://www.lediaocha.com/r/gp5nrk
https://www.lediaocha.com/r/vx18p5
https://www.lediaocha.com/r/z98poo
https://www.lediaocha.com/r/4wmk5y
https://www.lediaocha.com/r/nqw49p
https://www.lediaocha.com/r/5owg56
https://www.lediaocha.com/r/xor1mk
https://www.lediaocha.com/r/pw6rnx
https://www.lediaocha.com/r/mpmvz9
https://www.lediaocha.com/r/oxovnq
https://www.lediaocha.com/r/97lq4e
https://www.lediaocha.com/r/2gpx4k
https://www.lediaocha.com/r/gp5n2k
https://www.lediaocha.com/r/vx18n5
https://www.lediaocha.com/r/z98pno
https://www.lediaocha.com/r/4wmk4y
https://www.lediaocha.com/r/nqw4np
https://www.lediaocha.com/r/5owg46
https://www.lediaocha.com/r/xor1nk
https://www.lediaocha.com/r/pw6rqx
https://www.lediaocha.com/r/mpmvn9
https://www.lediaocha.com/r/oxoveq
https://www.lediaocha.com/r/97lqye
https://www.lediaocha.com/r/2gpxyk
https://www.lediaocha.com/r/gp5nek
https://www.lediaocha.com/r/vx18o5
https://www.lediaocha.com/r/z98p2o
https://www.lediaocha.com/r/4wmkyy
https://www.lediaocha.com/r/nqw4ep
https://www.lediaocha.com/r/5owgy6
https://www.lediaocha.com/r/xor19k
https://www.lediaocha.com/r/pw6rzx
https://www.lediaocha.com/r/mpmvq9
https://www.lediaocha.com/r/oxovrq
https://www.lediaocha.com/r/97lqge
https://www.lediaocha.com/r/2gpxwk
https://www.lediaocha.com/r/gp5n6k
https://www.lediaocha.com/r/vx18w5
https://www.lediaocha.com/r/z98plo
https://www.lediaocha.com/r/4wmk6y
https://www.lediaocha.com/r/nqw4vp
https://www.lediaocha.com/r/5owg96
https://www.lediaocha.com/r/xor16k
https://www.lediaocha.com/r/pw6rmx
https://www.lediaocha.com/r/mpmve9
https://www.lediaocha.com/r/pw6rm8
https://www.lediaocha.com/r/mpmvel
https://www.lediaocha.com/r/oxov0y
https://www.lediaocha.com/r/97lq0w
https://www.lediaocha.com/r/2gpxvr
https://www.lediaocha.com/r/gp5n1r
https://www.lediaocha.com/r/vx182o
https://www.lediaocha.com/r/z98pvv
https://www.lediaocha.com/r/4wmkzo
https://www.lediaocha.com/r/nqw4p7
https://www.lediaocha.com/r/5owgwx
https://www.lediaocha.com/r/xor1r7
https://www.lediaocha.com/r/pw6r68
https://www.lediaocha.com/r/mpmvml
https://www.lediaocha.com/r/oxovoy
https://www.lediaocha.com/r/97lqlw
https://www.lediaocha.com/r/2gpxpr
https://www.lediaocha.com/r/gp5n5r
https://www.lediaocha.com/r/vx181o
https://www.lediaocha.com/r/z98p8v
https://www.lediaocha.com/r/4wmkmo
https://www.lediaocha.com/r/nqw4w7
https://www.lediaocha.com/r/5owg6x
https://www.lediaocha.com/r/xor1v7
https://www.lediaocha.com/r/pw6ro8
https://www.lediaocha.com/r/mpmv0l
https://www.lediaocha.com/r/oxovwy
https://www.lediaocha.com/r/97lqkw
https://www.lediaocha.com/r/2gpxmr
https://www.lediaocha.com/r/gp5n8r
https://www.lediaocha.com/r/vx18go
https://www.lediaocha.com/r/z98pqv
https://www.lediaocha.com/r/4wmkoo
https://www.lediaocha.com/r/nqw4m7
https://www.lediaocha.com/r/5owg1x
https://www.lediaocha.com/r/xor187
https://www.lediaocha.com/r/pw6rl8
https://www.lediaocha.com/r/mpmvol
https://www.lediaocha.com/r/oxov9y
https://www.lediaocha.com/r/97lq8w
https://www.lediaocha.com/r/2gpxqr
https://www.lediaocha.com/r/gp5nyr
https://www.lediaocha.com/r/vx18ro
https://www.lediaocha.com/r/z98pev
https://www.lediaocha.com/r/4wmkgo
https://www.lediaocha.com/r/nqw467
https://www.lediaocha.com/r/5owg2x
https://www.lediaocha.com/r/xor1k7
https://www.lediaocha.com/r/pw6r08
https://www.lediaocha.com/r/mpmv5l
https://www.lediaocha.com/r/pw6r0y
https://www.lediaocha.com/r/mpmv58
https://www.lediaocha.com/r/oxovp5
https://www.lediaocha.com/r/97lqv5
https://www.lediaocha.com/r/2gpx6y
https://www.lediaocha.com/r/gp5nz1
https://www.lediaocha.com/r/vx18lg
https://www.lediaocha.com/r/z98p11
https://www.lediaocha.com/r/4wmkv7
https://www.lediaocha.com/r/nqw4rx
https://www.lediaocha.com/r/5owgzn
https://www.lediaocha.com/r/xor1g5
https://www.lediaocha.com/r/pw6rey
https://www.lediaocha.com/r/mpmv18
https://www.lediaocha.com/r/oxov85
https://www.lediaocha.com/r/97lqx5
https://www.lediaocha.com/r/2gpx2y
https://www.lediaocha.com/r/gp5nx1
https://www.lediaocha.com/r/vx189g
https://www.lediaocha.com/r/z98pz1
https://www.lediaocha.com/r/4wm077
https://www.lediaocha.com/r/nqwy0x
https://www.lediaocha.com/r/5owmxn
https://www.lediaocha.com/r/xorxy5
https://www.lediaocha.com/r/pw6yxy
https://www.lediaocha.com/r/mpmy78
https://www.lediaocha.com/r/oxoym5
https://www.lediaocha.com/r/97l9m5
https://www.lediaocha.com/r/2gpk0y
https://www.lediaocha.com/r/gp5oq1
https://www.lediaocha.com/r/vx1k7g
https://www.lediaocha.com/r/z98r01
https://www.lediaocha.com/r/4wm0w7
https://www.lediaocha.com/r/nqwyqx
https://www.lediaocha.com/r/5owmon
https://www.lediaocha.com/r/xorxo5
https://www.lediaocha.com/r/pw6ywy
https://www.lediaocha.com/r/mpmyp8
https://www.lediaocha.com/r/oxoyx5
https://www.lediaocha.com/r/97l975
https://www.lediaocha.com/r/2gpkgy
https://www.lediaocha.com/r/gp5op1
https://www.lediaocha.com/r/vx1kxg
https://www.lediaocha.com/r/z98r91
https://www.lediaocha.com/r/4wm0e7
https://www.lediaocha.com/r/nqwyxx
https://www.lediaocha.com/r/5owmen
https://www.lediaocha.com/r/qo9q7v
https://www.lediaocha.com/r/0nek76
https://www.lediaocha.com/r/wwv8yl
https://www.lediaocha.com/r/0nek74
https://www.lediaocha.com/r/wwv8yn
https://www.lediaocha.com/r/66ow8l
https://www.lediaocha.com/r/ln0x90
https://www.lediaocha.com/r/kgp5om
https://www.lediaocha.com/r/1pnk29
https://www.lediaocha.com/r/r6lyr6
https://www.lediaocha.com/r/8v96nn
https://www.lediaocha.com/r/e85mgq
https://www.lediaocha.com/r/ypz8m5
https://www.lediaocha.com/r/7p6omw
https://www.lediaocha.com/r/qo9qr0
https://www.lediaocha.com/r/0nek24
https://www.lediaocha.com/r/wwv8pn
https://www.lediaocha.com/r/66ow0l
https://www.lediaocha.com/r/ln0x60
https://www.lediaocha.com/r/kgp5rm
https://www.lediaocha.com/r/1pnkg9
https://www.lediaocha.com/r/r6lyq6
https://www.lediaocha.com/r/8v968n
https://www.lediaocha.com/r/e85m4q
https://www.lediaocha.com/r/ypz8y5
https://www.lediaocha.com/r/7p6o9w
https://www.lediaocha.com/r/qo9q40
https://www.lediaocha.com/r/0nek14
https://www.lediaocha.com/r/wwv87n
https://www.lediaocha.com/r/66ow7l
https://www.lediaocha.com/r/ln0xq0
https://www.lediaocha.com/r/kgp54m
https://www.lediaocha.com/r/1pnky9
https://www.lediaocha.com/r/r6ly16
https://www.lediaocha.com/r/8v96ln
https://www.lediaocha.com/r/e85mqq
https://www.lediaocha.com/r/ypz8o5
https://www.lediaocha.com/r/7p6ovw
https://www.lediaocha.com/r/qo9q10
https://www.lediaocha.com/r/0neky4
https://www.lediaocha.com/r/wwv8mn
https://www.lediaocha.com/r/66owel
https://www.lediaocha.com/r/ln0x80
https://www.lediaocha.com/r/kgp52m
https://www.lediaocha.com/r/1pnke9
https://www.lediaocha.com/r/r6lyz6
https://www.lediaocha.com/r/8v96xn
https://www.lediaocha.com/r/e85mxq
https://www.lediaocha.com/r/ypz8q5
https://www.lediaocha.com/r/7p6oxw
https://www.lediaocha.com/r/qo9qg0
https://www.lediaocha.com/r/0nekv4
https://www.lediaocha.com/r/wwv8gn
https://www.lediaocha.com/r/0nekv0
https://www.lediaocha.com/r/wwv8gv
https://www.lediaocha.com/r/66owgv
https://www.lediaocha.com/r/ln0x1k
https://www.lediaocha.com/r/kgp5xg
https://www.lediaocha.com/r/1pnkxg
https://www.lediaocha.com/r/r6lyv1
https://www.lediaocha.com/r/8v96ee
https://www.lediaocha.com/r/e85mzo
https://www.lediaocha.com/r/ypz85k
https://www.lediaocha.com/r/7p6o1z
https://www.lediaocha.com/r/qo9qvn
https://www.lediaocha.com/r/0nekx0
https://www.lediaocha.com/r/wwv8xv
https://www.lediaocha.com/r/66owxv
https://www.lediaocha.com/r/ln0xvk
https://www.lediaocha.com/r/kgp55g
https://www.lediaocha.com/r/1pnkkg
https://www.lediaocha.com/r/r6lyy1
https://www.lediaocha.com/r/8v966e
https://www.lediaocha.com/r/e85mmo
https://www.lediaocha.com/r/ypz88k
https://www.lediaocha.com/r/7p6ooz
https://www.lediaocha.com/r/qo9qqn
https://www.lediaocha.com/r/0nekk0
https://www.lediaocha.com/r/wwv88v
https://www.lediaocha.com/r/66owwv
https://www.lediaocha.com/r/ln0xxk
https://www.lediaocha.com/r/kgp50g
https://www.lediaocha.com/r/1pnkqg
https://www.lediaocha.com/r/r6ly21
https://www.lediaocha.com/r/8v96oe
https://www.lediaocha.com/r/e85moo
https://www.lediaocha.com/r/ypz8ek
https://www.lediaocha.com/r/7p6owz
https://www.lediaocha.com/r/qo9qln
https://www.lediaocha.com/r/0nek60
https://www.lediaocha.com/r/wwv8ev
https://www.lediaocha.com/r/66owmv
https://www.lediaocha.com/r/ln0xmk
https://www.lediaocha.com/r/kgp5zg
https://www.lediaocha.com/r/1pnk6g
https://www.lediaocha.com/r/r6lye1
https://www.lediaocha.com/r/8v96me
https://www.lediaocha.com/r/e85mlo
https://www.lediaocha.com/r/ypz87k
https://www.lediaocha.com/r/7p6o0z
https://www.lediaocha.com/r/qo9qzn
https://www.lediaocha.com/r/0nekq0
https://www.lediaocha.com/r/wwv84v
https://www.lediaocha.com/r/0nekq9
https://www.lediaocha.com/r/wwv842
https://www.lediaocha.com/r/66ow26
https://www.lediaocha.com/r/ln0xl6
https://www.lediaocha.com/r/kgp592
https://www.lediaocha.com/r/1pnkwx
https://www.lediaocha.com/r/r6lym2
https://www.lediaocha.com/r/8v96gg
https://www.lediaocha.com/r/e85mp0
https://www.lediaocha.com/r/ypz8kn
https://www.lediaocha.com/r/7p6ok2
https://www.lediaocha.com/r/qo9q09
https://www.lediaocha.com/r/0nekm9
https://www.lediaocha.com/r/wwv8l2
https://www.lediaocha.com/r/66owr6
https://www.lediaocha.com/r/ln0x56
https://www.lediaocha.com/r/kgp512
https://www.lediaocha.com/r/1pnkrx
https://www.lediaocha.com/r/r6ly52
https://www.lediaocha.com/r/8v96rg
https://www.lediaocha.com/r/e85m60
https://www.lediaocha.com/r/ypz80n
https://www.lediaocha.com/r/7p6o72
https://www.lediaocha.com/r/qo9q59
https://www.lediaocha.com/r/0nek89
https://www.lediaocha.com/r/wwv852
https://www.lediaocha.com/r/66owz6
https://www.lediaocha.com/r/ln0x26
https://www.lediaocha.com/r/kgp5q2
https://www.lediaocha.com/r/1pnk4x
https://www.lediaocha.com/r/r6ly02
https://www.lediaocha.com/r/8v967g
https://www.lediaocha.com/r/e85m00

