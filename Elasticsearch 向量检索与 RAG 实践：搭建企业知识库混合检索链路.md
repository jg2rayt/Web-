# Elasticsearch 向量检索与 RAG 实践：搭建企业知识库混合检索链路.md
## 一、背景：企业知识库的检索痛点
绝大多数企业内部沉淀了海量非结构化数据：产品手册、运维文档、会议纪要、接口文档、内部规范、历史工单。传统基于关键词的检索（ES原生BM25）在这类场景存在明显短板：
1. **语义匹配能力弱**：用户提问和文档用词不一致时，关键词命中失败。例如用户搜“服务超时怎么排查”，文档写的是“接口响应耗时过长定位方案”，BM25很难召回。
2. **同义词、概念理解不足**：无法识别业务同义词、缩写、领域专有名词。
3. **无法支撑大模型问答**：单纯关键词拿到的文档片段，容易出现上下文不相关，送入LLM后产生幻觉、答非所问。

RAG（检索增强生成）的核心思路，就是**先检索、后生成**：从知识库中取出和用户问题最相关的参考片段，交给大模型基于真实文档回答，降低幻觉。

而 Elasticsearch 自7.x版本开始逐步支持向量字段，8.x完善了向量检索能力，天然具备两大优势：
- 保留成熟的**BM25关键词检索**能力，支持过滤、权限、分片、分页、日志统计；
- 新增`dense_vector`向量类型，支持向量相似度检索；
- 一套存储同时保存原始文本+向量，不用维护两套独立数据库（关键词库+向量库），大幅降低运维成本。

所以企业知识库最优方案之一，就是**ES混合检索（BM25关键词检索 + 向量语义检索）+ RRF结果融合**，兼顾关键词精准命中和语义理解能力。

## 二、整体架构设计
整套企业知识库混合检索链路分为5大模块：文档预处理、向量化入库、检索层（混合检索+结果融合）、重排、LLM生成回答。

### 架构流程
1. **文档接入与预处理**
    采集PDF、Markdown、Word、网页文档，做清洗：去除页眉页脚、多余换行、无效特殊字符；再执行**文本分块（Chunk）**。
    > 分块是RAG最容易踩坑的环节：块太大，向量语义混杂，召回精度下降；块太小，丢失完整上下文，LLM回答缺少信息。
    > 企业知识库推荐：块大小 300～800 token，块重叠（overlap）50～150 token，保证段落上下文不被生硬切断。

2. **文本向量化**
    调用Embedding模型，把每个文本块转为固定维度向量（如`text-embedding`、bge、bge-small等开源向量模型），文本块原文 + 向量 + 元数据（文档来源、部门、权限标签、更新时间）一起写入Elasticsearch。

3. **ES混合检索**
    同时并行发起两路检索：
    - BM25关键词检索：基于用户问题关键词，召回字面相关文本块；
    - 向量检索：将用户问题向量化，使用ES的knn向量检索，召回语义相似文本块。

4. **结果融合（RRF 倒数排名融合）**
    两路检索会返回各自独立的文档列表与分数，BM25分数和向量相似度分数**量纲不一样，不能直接相加**。
    RRF（Reciprocal Rank Fusion，倒数排名融合）不依赖原始分数，只依靠文档在两个结果集中的排名计算融合得分，是混合检索场景首选方案。

5. **重排（Rerank，可选但推荐）**
    混合检索得到TopN候选片段，送入CrossEncoder重排模型，对问题-文本块做精细相关性打分，过滤掉语义看似相近但实际无关的噪声文档，进一步提升召回质量，减少送入大模型的上下文长度，节约LLM成本。

6. **Prompt构造 + LLM生成答案**
    将重排后的高质量参考片段，拼接进系统Prompt，交给大模型，让模型严格基于参考文档回答，并且标注信息来源文档。

## 三、Elasticsearch索引结构设计
### 1. 创建索引 Mapping
核心字段：
- `content`：文本块原文，用于BM25检索；
- `content_vector`：dense_vector向量字段，用于knn向量检索；
- `doc_title`：文档标题；
- `source_path`：文档路径；
- `department`：部门标签（用于权限过滤）；
- `update_time`：文档更新时间；
- `chunk_id`：文本块唯一ID；
- `tags`：业务标签。

示例Mapping（ES 8.x）
```json
PUT /enterprise_knowledge_base
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "ik_max_word"
      },
      "content_vector": {
        "type": "dense_vector",
        "dims": 768,
        "index": true,
        "similarity": "cosine"
      },
      "doc_title": {"type": "keyword"},
      "source_path": {"type": "keyword"},
      "department": {"type": "keyword"},
      "update_time": {"type": "date"},
      "chunk_id": {"type": "keyword"},
      "tags": {"type": "keyword"}
    }
  }
}
```
> 参数说明：
> - `dims`：向量维度，和Embedding模型输出维度保持一致；
> - `index:true`：开启向量索引，加速knn检索；
> - `similarity:cosine`：余弦相似度，适合Embedding向量场景；
> - 中文检索推荐IK分词器，提升BM25中文关键词召回效果。

### 2. 写入单条Chunk示例
```json
POST /enterprise_knowledge_base/_doc
{
  "chunk_id": "chunk_001",
  "doc_title": "API接口超时运维手册",
  "source_path": "/docs/ops/api_timeout.md",
  "department": "ops",
  "update_time": "2026-05-10",
  "tags": ["运维","接口"],
  "content": "当出现接口响应超时，优先排查网关连接数、数据库慢查询，其次检查下游服务GC与网络丢包。",
  "content_vector": [0.012,0.034,...]
}
```

## 四、混合检索与RRF融合实现
### 1. 并行检索思路
用户输入问题：`接口超时如何排查？`
1. 对问题做关键词提取，执行BM25查询；
2. 问题文本调用Embedding模型生成query_vector；
3. ES执行knn向量查询；
4. 获取两个结果列表，使用RRF公式计算融合分数：
$$RRF(d)= \sum\frac{1}{k + rank(d)}$$
k一般取60，rank是文档在检索结果中的排名（从1开始）。文档排名越靠前，RRF分数越高。

### 2. ES knn向量检索请求示例
```json
GET /enterprise_knowledge_base/_search
{
  "knn": {
    "field": "content_vector",
    "query_vector": [0.021,0.056,...],
    "k": 10,
    "num_candidates": 50
  },
  "_source": ["chunk_id","doc_title","content","source_path"]
}
```
> num_candidates：候选集数量，会在更大候选集中筛选TopK，提高召回精度，代价是消耗更多CPU。

### 3. BM25关键词检索示例
```json
GET /enterprise_knowledge_base/_search
{
  "query": {
    "match": {
      "content": "接口超时如何排查"
    }
  },
  "_source": ["chunk_id","doc_title","content","source_path"]
}
```

> ES8.0+ 原生支持**knn+bool复合查询**，可以直接在一个请求里同时做向量检索+关键词检索+权限过滤，适合简单场景；复杂场景（需要独立控制两路召回数量、自定义RRF）建议代码侧分别查询后自行融合排名。

## 五、核心调优策略（企业生产环境重点）
### 1. 分块策略调优
- 结构化文档（规范、清单）：小块，300token；
- 大段叙述文档（方案、设计文档）：600～800token；
- 重叠overlap不能省略，避免跨段落信息丢失；
- 优先按语义断点分割，不要机械按字符切割（例如不要在一句话中间截断）。

### 2. Embedding模型选型
- 内网私有化部署：BGE系列（bge-base、bge-large），中文效果优秀；
- 云端API：各厂商Embedding服务；
> 重要：**入库向量和查询向量必须使用同一个Embedding模型**，否则向量空间不一致，召回完全失效。

### 3. ES向量检索性能调优
1. 向量字段开启索引，向量维度不要盲目选高维，768维足够大部分企业知识库；
2. 分片规划：向量检索CPU开销高于普通文本检索，分片数根据节点CPU核数合理分配；
3. 内存：向量索引会占用大量堆外内存，ES节点内存配置是重点，避免OOM；
4. 过滤前置：权限、时间范围过滤尽量放在检索前，减少向量计算的数据量。

### 4. RRF参数调优
k值默认60；如果关键词检索优先级更高，可以降低k；想更看重向量语义召回，可增大k。两路召回的候选数量需要平衡，一般BM25取Top20，向量取Top20，融合后取Top8送入重排。

### 5. 重排模块的价值
混合检索容易召回“语义相近但是答非所问”的噪声文本块。CrossEncoder重排模型输入是【问题+文本块】配对，做精细相关性打分，可以把低相关片段过滤，减少送入大模型的上下文token，降低LLM费用，同时减少幻觉。

## 六、RAG问答Prompt设计示例
```
你是企业内部知识库助手，请严格参考下面提供的文档片段回答用户问题，禁止编造文档不存在的信息。
如果文档中没有相关内容，请直接告知“知识库暂无相关资料”，不要自行推测。
参考文档片段：
{{context}}
用户问题：{{question}}
回答要求：
1. 答案简洁清晰，分点描述；
2. 回答末尾标注引用文档来源；
```

## 七、常见踩坑与解决方案
1. **向量召回结果完全不相关**
    排查：入库Embedding和查询Embedding模型不一致；向量维度和mapping定义不匹配；向量没有归一化（部分模型需要）。
2. **ES向量查询CPU占用极高，查询慢**
    排查：num_candidates设置过大；分片不合理；单节点向量数据量过大；没有做好前置过滤。
3. **BM25和向量检索结果冲突，融合效果差**
    排查：直接相加分数是错误做法，改用RRF；两路召回候选集数量不均衡；分块粒度不合适。
4. **大模型幻觉严重**
    排查：召回片段相关性低，缺少重排；Prompt约束不足；上下文塞入太多无关文档。
5. **文档更新后知识库不生效**
    排查：文档更新时，需要重新分块、重新生成向量，更新ES对应的文档记录，旧Chunk要做删除。

## 八、总结与适用边界
Elasticsearch向量检索+RAG混合检索方案，非常适合**中小规模企业私有化知识库**：一套存储同时承载关键词检索和向量检索，复用ES成熟的权限、分片、日志、运维能力，不用额外引入独立向量数据库，降低架构复杂度。

这套方案不是万能的，有适用边界：
- 优势：兼顾关键词精准命中 + 语义检索；支持权限过滤、文档管理、历史检索统计；运维成本低；可私有化部署。
- 局限：当向量规模达到亿级以上，ES向量检索性能相比专用向量数据库会有差距；海量向量场景需要考虑分片拆分、冷热分离。

在企业内部知识库场景，绝大多数业务体量下，ES混合检索RAG方案足够稳定落地，是兼顾成本、开发效率、检索效果的优选方案。后续可以继续迭代：多轮对话记忆、文档增量更新、检索评估集构建，持续量化召回指标（Recall、Precision）来迭代优化整套RAG链路。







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
