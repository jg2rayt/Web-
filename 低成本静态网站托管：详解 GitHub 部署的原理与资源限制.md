# 低成本静态网站托管：详解 GitHub 部署的原理与资源限制.md
## 前言
对于个人博客、项目文档、作品集、技术笔记这类纯静态站点，很多开发者优先选择 GitHub 部署方案。它最大优势就是**零服务器成本、基于 Git 驱动、搭配 GitHub Actions 实现自动化发布**，几乎不用自己维护服务器。但 GitHub Pages 并不是通用云主机，底层架构、服务边界、资源配额都有明确规则，很多人上线后遇到访问限流、构建失败、站点下线，本质都是不理解它的底层原理与资源限制。本文拆解 GitHub 静态站点托管完整原理，逐条梳理官方资源配额，同时给出优化策略与选型边界。

## 一、GitHub Pages 部署底层原理
### 1. 核心本质：静态文件 CDN 托管，无服务端运行环境
GitHub Pages 是**纯静态资源托管服务**，不会提供应用服务器、数据库、服务端脚本运行环境。它只负责分发 HTML、CSS、JavaScript、图片、字体这类静态文件，PHP、Python、Node.js 后端代码无法在 Pages 服务器执行。

整体工作链路分为两种模式：
1. **分支直接部署模式（Deploy from a branch）**
    读取仓库指定分支（main）或者 `/docs` 目录下的文件，直接把目录内静态资源推送到 GitHub 全球 CDN 节点。每次提交代码后，GitHub 内置构建系统扫描文件，生成站点缓存对外提供访问。这个模式自带官方构建频率限制（10次/小时软限制）。
2. **GitHub Actions 自定义工作流部署模式**
    也是我们前面文章重点讲解的方案。当代码 Push / PR 触发工作流，GitHub 云 Runner 拉取源码，执行依赖安装、项目打包（`npm run build`），生成静态产物；再将打包后的 `dist` 目录，推送到 `gh-pages` 分支，最后通知 Pages 服务读取该分支资源并更新 CDN 缓存。
    > 重点：**自定义 Actions 工作流部署，不再受“10次/小时构建”的软限制**，但其他存储、带宽、构建超时限制依然生效。

### 2. 域名与 HTTPS 原理
- 默认提供 `用户名.github.io` 二级域名，自动签发 HTTPS 证书；
- 支持绑定自定义域名，只需要在仓库添加 `CNAME` 文件，在域名服务商配置 CNAME 解析记录，GitHub 会自动申请 Let’s Encrypt SSL 证书，全程免费。
- 注意：自定义域名解析生效存在缓存时间，证书签发也可能需要几分钟；如果域名配置错误，会出现 HTTPS 证书报错。

### 3. 触发更新机制
GitHub Pages 是**基于 Git 事件驱动**：代码提交、合并分支、手动触发 Actions，才会触发站点构建与资源更新。静态文件更新后 CDN 存在缓存，部分资源会出现延迟生效，这也是很多人部署完页面没变化的核心原因。

## 二、GitHub Pages 官方资源限制明细
> 区分两个概念：**硬限制（超出直接失败）**、**软限制（超量后可能降速、429限流、收到官方邮件，无直接扣费，但不保证服务可用）**

| 资源项 | 限制数值 | 类型 | 说明 |
|---|---|---|---|
| 发布站点产物大小 | 最大 1GB | 硬限制 | build 输出的静态文件总大小，超过直接发布失败 |
| 源码仓库推荐上限 | 1GB | 建议限制 | 源码仓库本身建议不超过1GB，源码包含大量图片、视频会占用仓库容量 |
| 月带宽 | 100GB | 软限制 | 每月站点流量，超过后可能限流、返回429，甚至站点暂时无法访问 |
| 内置构建频率 | 10次/小时 | 软限制 | 分支直接部署模式生效；自定义 Actions 部署不受此条约束 |
| 单次部署超时 | 10分钟 | 硬限制 | 构建打包超过10分钟，工作流直接超时失败 |
| 单仓库站点数量 | 1个站点 | 硬限制 | 一个仓库只能部署一个 Pages 站点；账号只能有1个用户主站点（username.github.io） |

> 补充文件限制：单文件上限100MB，不适合存放视频、大压缩包；大文件建议放到第三方对象存储/图床，静态站点只放页面资源。

### GitHub Actions 配套额度（自动化流水线资源）
如果使用 Actions 完成打包部署，流水线本身也有独立配额，和 Pages 站点带宽分开计算：
1. **公开仓库**：GitHub 托管 Linux 运行器免费使用，无分钟计费；
2. **私有仓库**：免费账号每月包含12美元计算额度，Artifact 构件存储500MB，超出额度会产生费用；
3. 并发任务限制：免费账号最多20个并发Job；
4. 缓存：单仓库缓存空间上限10GB，缓存会自动淘汰旧缓存，用于优化前端项目安装依赖速度。

> 业务坑点：私有仓库做自动化部署时，若频繁提交、长时间打包，会消耗 Actions 计算额度，超额会扣费；纯公开仓库的静态站点部署，Actions 几乎不会产生费用。

## 三、使用规则限制（很多开发者容易忽略）
1. **业务用途限制**
GitHub Pages 官方条款不建议用作电商、线上交易、SaaS 商业业务站点，不适合承载交易、支付场景，仅适合个人博客、项目文档、作品集、开源介绍页面这类非交易类站点。如果用于商业交易类网站，官方有权停止服务。

2. **权限与访问限制**
GitHub Pages 发布出来的站点**全部是公网可访问**。即使源码放在私有仓库，部署出来的网页任何人都能打开，**无法实现网页登录鉴权、内网私有文档访问**，不要用来存放内部敏感文档。

3. **没有SLA保障**
GitHub Pages 属于免费福利服务，不提供服务等级协议。遇到节点故障、CDN 缓存异常、限流时，没有官方紧急运维支持；高流量生产业务不能依赖它。

4. **国内访问问题**
GitHub Pages 的 CDN 海外节点为主，国内访问延迟波动大，偶尔出现打不开、资源加载缓慢。面向国内大量用户的站点，建议搭配 CDN 反向代理（如 Cloudflare）做加速。

## 四、资源超限的常见现象与优化方案
### 场景1：站点体积接近1GB
现象：打包构建成功，但发布失败；仓库体积持续膨胀。
优化方案：
- 图片压缩：WebP/AVIF 格式，大图片迁移至图床，不要打包进静态产物；
- 视频资源外链，不要内置到站点；
- 构建时使用打包工具压缩资源，剔除无用JS、SourceMap；
- `.gitignore` 忽略本地构建产物、依赖文件夹，不要把 `node_modules` 提交到仓库。

### 场景2：月带宽接近100GB软限制
现象：高访问量页面返回 `429 Too Many Requests`，浏览器打不开，收到 GitHub 提醒邮件。
优化方案：
- 接入第三方 CDN 缓存静态资源，把流量转移到外部CDN，减少回源 GitHub；
- 静态资源开启强缓存，减少重复请求；
- 热门大文件外置到对象存储，不占用 Pages 带宽；
- 访问量持续突破100GB/月，建议迁移到专门静态托管平台。

### 场景3：构建超时超过10分钟
现象：Actions workflow 运行到10分钟直接终止，部署失败。
优化方案：
- 开启 Actions 缓存，缓存 `node_modules`，避免每次都重装依赖；
- 拆分构建任务，减少打包计算量；
- 精简项目，减少页面数量、减少静态资源；
- 对于超大型文档站，可以本地预构建产物，只上传打包结果，不在云端打包。

### 场景4：频繁触发构建，浪费流水线资源
现象：短时间多次 Push，反复触发打包，消耗 Actions 资源。
优化方案：
- 在 workflow 配置过滤分支，只在 main/master 分支推送才触发部署；
- 增加并发取消策略：新提交自动取消上一次正在运行的构建；
- PR 只做代码检查、单元测试，不执行发布，合并到主分支才部署上线。

## 五、选型判断：什么时候适合用 GitHub 托管静态站点？什么时候不适合？
✅ **推荐场景**
- 个人技术博客、开源项目文档、简历作品集；
- 低访问量（月PV几万以内）、纯静态页面；
- 希望用 Git 管理网站内容，自动化发布，追求零托管成本；
- 海外用户为主的项目文档。

❌ **不推荐场景**
- 电商、付费业务、SaaS 交易网站；
- 面向国内海量用户，对访问速度稳定性要求极高；
- 需要会员登录、表单后端、数据库、实时服务端逻辑；
- 月流量持续超过100GB、大量视频资源；
- 企业内部私密文档，需要网页权限控制。

## 六、低成本方案组合推荐
GitHub Pages + GitHub Actions 负责源码管理、自动构建；搭配 Cloudflare CDN 做缓存加速，分担带宽压力，同时优化国内访问速度。这套组合全程免费，是个人静态站点性价比最高方案。
如果站点流量持续上涨，超出 GitHub Pages 的软限制，可以平滑迁移至 Cloudflare Pages、Vercel、Netlify 等静态托管平台，工作流改动很小。

## 结尾总结
GitHub 静态网站托管本质是**Git驱动+CDN分发**的纯静态托管服务，低成本甚至免费是它最大亮点，但它不是全能云服务器。1GB站点大小、100GB每月带宽软限制、10分钟构建超时、无法运行服务端代码、业务使用条款约束，是选型必须提前评估的关键点。

合理利用缓存、资源瘦身、CDN 分流，个人博客与项目文档完全可以长期稳定运行；但一旦业务流量、业务形态超出它的定位，就要提前规划迁移方案，避免站点突然下线。

---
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
https://www.v-tianjin.com/user/1620
https://www.v-tianjin.com/user/3082
https://www.v-tianjin.com/user/1281
https://www.v-tianjin.com/user/7355
https://www.v-tianjin.com/user/8708
https://www.v-tianjin.com/user/5594
https://www.v-tianjin.com/user/77041
https://www.v-tianjin.com/user/7577
https://www.v-tianjin.com/user/9191
https://www.v-tianjin.com/user/3672
https://www.v-tianjin.com/user/2939
https://www.v-tianjin.com/user/4469
https://www.v-tianjin.com/user/4551
https://www.v-tianjin.com/user/3457
https://www.v-tianjin.com/user/3209
https://www.v-tianjin.com/user/6557
https://www.v-tianjin.com/user/6755
https://www.v-tianjin.com/user/1096
https://www.v-tianjin.com/user/3646
https://www.v-tianjin.com/user/4221
https://www.v-tianjin.com/user/3968
https://www.v-tianjin.com/user/3063
https://www.v-tianjin.com/user/8738
https://www.v-tianjin.com/user/1146
https://www.v-tianjin.com/user/4234
https://www.v-tianjin.com/user/8069
https://www.v-tianjin.com/user/1650
https://www.v-tianjin.com/user/92861
https://www.v-tianjin.com/user/3491
https://www.v-tianjin.com/user/1262
https://www.v-tianjin.com/user/4822
https://www.v-tianjin.com/user/5488
https://www.v-tianjin.com/user/5650
https://www.v-tianjin.com/user/6564
https://www.v-tianjin.com/user/6380
https://www.v-tianjin.com/user/5477
https://www.v-tianjin.com/user/5569
https://www.v-tianjin.com/user/7952
https://www.v-tianjin.com/user/5274
https://www.v-tianjin.com/user/9267
https://www.v-tianjin.com/user/1191
https://www.v-tianjin.com/user/3383
https://www.v-tianjin.com/user/3940
https://www.v-tianjin.com/user/2971
https://www.v-tianjin.com/user/2807
https://www.v-tianjin.com/user/2781
https://www.v-tianjin.com/user/8533
https://www.v-tianjin.com/user/6151
https://www.v-tianjin.com/user/45071
https://www.v-tianjin.com/user/90441
https://www.v-tianjin.com/user/3590
