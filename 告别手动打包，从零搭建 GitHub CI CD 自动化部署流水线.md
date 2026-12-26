# 告别手动打包，从零搭建 GitHub CI CD 自动化部署流水线.md
## 前言
开发静态网站、前端项目、技术文档站点时，传统上线流程总绕不开重复操作：本地写完代码、`npm run build` 打包、检查dist资源、手动上传静态文件、提交产物分支。一旦项目迭代频繁，手动打包部署很容易出现各种问题：本地环境差异导致打包产物不一致、忘记打包直接提交源码、资源路径写错、漏更新文件，多人协作时版本混乱问题会更加突出。

GitHub CI/CD 依托内置的 GitHub Actions，无需购买服务器、不依赖 Jenkins、GitLab CI 等外部服务，直接托管在 GitHub 仓库中。核心目标：**代码 push 到指定分支，自动拉取源码、安装依赖、执行构建、运行校验、部署上线**。配置一次，后续开发只需要正常提交代码，流水线自动完成全部发布流程。本文从零完整搭建通用CI/CD流水线，包含流水线设计、工作流编写、分支策略、构建校验、部署、权限配置、性能优化与故障排查，Vue / React / VitePress / Hugo 等项目均可复用。

> 前置准备
1. GitHub 账号，准备好前端/静态项目仓库
2. 本地 Git 环境，能够正常拉取、提交代码到远程仓库
3. 项目可在本地正常打包，打包命令输出静态资源目录（dist）

## 一、CI/CD 流水线整体设计思路
CI（持续集成）：代码提交后自动拉取代码、安装依赖、代码检查、单元测试、项目打包，提前发现代码错误、构建异常，保证代码库稳定。
CD（持续部署）：CI流程执行成功之后，自动将构建产物部署到目标环境。

我们设计一套标准流水线，分为两大阶段：
1. CI阶段：代码拉取 → 初始化运行环境 → 安装依赖 → 代码Lint校验 → 单元测试 → 项目打包构建
2. CD阶段：构建成功后，将dist静态资源部署至GitHub Pages

> 分支策略（最佳实践）
- `dev`：开发分支，日常开发提交，触发CI（只做构建校验，**不部署**）
- `main`：生产主分支，合并代码到此分支，CI校验通过后执行CD自动上线
实现开发环境校验、生产环境发布分离，避免未测试代码直接发布到线上。

## 二、仓库基础权限配置（流水线必备）
很多新手写完工作流，部署阶段报错，根源是仓库Workflow权限不足。
1. 进入仓库 `Settings` → `Actions` → `General`
2. 页面下滑找到 `Workflow permissions`
3. 权限选项修改为：**Read and write permissions**
4. 保存设置

> 作用：流水线运行时内置的 `GITHUB_TOKEN` 拥有仓库读写权限，能够推送打包产物到gh-pages分支，完成部署。
> 同时在yml配置头部声明权限，双重保障。

## 三、创建 GitHub Actions 工作流文件
GitHub Actions 工作流文件固定存放目录：`.github/workflows/`
在项目根目录创建文件夹，新建 `ci-cd.yml`，所有流水线逻辑写在这个yaml文件内。

### 完整流水线配置代码
```yaml
name: 前端CI/CD自动化流水线
# 触发规则：dev分支push只做CI校验；main分支push执行CI+CD部署
on:
  push:
    branches: [ dev, main ]

# 流水线权限声明
permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # Step1：拉取仓库完整源码
      - name: Checkout 拉取源码
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # Step2：配置Node运行环境
      - name: 设置Node.js环境
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      # Step3：安装项目依赖，使用国内镜像加速
      - name: 安装依赖
        run: npm install --registry=https://registry.npmmirror.com

      # Step4：代码规范校验 CI环节（可选，项目配置eslint才启用）
      - name: ESLint代码检查
        run: npm run lint

      # Step5：单元测试 CI环节（可选，有测试脚本开启）
      - name: 执行单元测试
        run: npm run test

      # Step6：项目打包构建
      - name: 构建打包生成静态资源
        run: npm run build

      # Step7：CD部署，仅main分支执行部署，dev分支跳过部署
      - name: 部署静态页面到GitHub Pages
        if: github.ref == 'refs/heads/main'
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### 配置详细解读
1. `on.push.branches: [dev, main]`
push到dev、main分支都会触发流水线。dev分支执行到打包为止；main分支打包成功后，执行部署。
`if: github.ref == 'refs/heads/main'` 条件判断：只有main分支才执行部署步骤，dev分支只做CI校验，保护线上环境。

2. `actions/checkout@v4`
官方Action，将远程仓库代码拉取到CI虚拟机环境。`fetch-depth:0` 获取完整git历史，部分场景需要。

3. `actions/setup-node@v4`
配置Node环境，`cache: 'npm'` 开启依赖缓存，后续流水线运行时复用缓存，大幅减少npm安装耗时。

4. `npm install --registry`
切换国内镜像，解决CI服务器访问国外npm源超时、依赖下载失败问题。

5. ESLint、单元测试步骤
属于CI质量门禁：代码有语法错误、单元测试失败，流水线直接终止，不会继续打包、更不会部署上线，拦截不合格代码。不需要的项目可以直接删除这两段。

6. peaceiris/actions-gh-pages@v4
社区成熟部署Action，自动读取publish_dir目录下静态文件，推送至gh-pages分支，GitHub Pages自动读取该分支作为网站资源。`GITHUB_TOKEN` 由GitHub自动注入，无需手动创建密钥。

## 四、提交工作流文件，测试流水线
1. 本地新增文件并提交
```bash
git add .github/workflows/ci-cd.yml
git commit -m "feat: 搭建GitHub CI/CD自动化流水线，区分开发/生产"
git push origin dev
```
2. 打开GitHub仓库，点击 `Actions` 标签，看到刚刚触发的工作流任务
3. 点击任务名称，展开每一步日志：
✅ 绿色：步骤执行成功
❌ 红色：执行失败，点击展开日志查看报错信息

- 推送到dev分支：流水线执行依赖安装、lint、测试、打包，**不会部署**，用于提前验证代码构建是否正常。
- 代码测试无误后，将dev分支合并到main分支，合并push触发流水线，打包完成自动部署上线。

访问地址：`https://用户名.github.io/仓库名`

## 五、项目打包路径坑点处理
Vite / Vue项目部署到 `xxx.github.io/仓库名` 二级子路径，打包后页面空白，静态资源404，是高频问题。
修改 vite.config.js，配置基础路径：
```js
import { defineConfig } from 'vite'
export default defineConfig({
  base: '/仓库名/'
})
```
> 如果后续绑定自定义域名，base改为 `./`。

## 六、流水线进阶优化方案
### 1. 缓存node_modules，提升构建速度
配置中 `cache: 'npm'` 已经开启缓存，CI会缓存依赖包。项目依赖很多时，构建耗时可以从几十秒缩短到几秒。

### 2. 部署消息通知
增加步骤，流水线成功/失败推送通知到钉钉、企业微信机器人，不用频繁打开GitHub查看执行状态。示例：
```yaml
- name: 部署完成通知
  if: github.ref == 'refs/heads/main'
  uses: fjogeleit/http-request-action@v1
  with:
    url: '你的机器人webhook地址'
    method: 'POST'
    contentType: 'application/json'
    data: '{"msgtype":"text","content":{"text":"GitHub CI/CD流水线：${{ job.status }}，仓库：${{ github.repository }}"}}'
```

### 3. 构建产物压缩
打包阶段开启gzip压缩，减小静态资源体积，优化页面加载速度。

### 4. 多环境打包变量
通过环境变量区分开发/生产打包，在构建步骤注入环境变量：
```yaml
- name: 构建打包
  run: npm run build
  env:
    ENV: production
```

## 七、常见流水线故障排查
1. **流水线执行失败：权限不足无法推送gh-pages**
检查仓库Workflow权限是否开启读写权限；yml头部 `permissions` 配置是否齐全。

2. **YAML语法报错，工作流无法启动**
YAML严格区分缩进，必须使用空格，不能用Tab。推荐本地使用VS Code YAML插件校验格式。

3. **npm依赖安装超时**
已经配置npmmirror镜像，如果依旧超时，可以增加超时时间，或者使用pnpm/yarn替换npm。

4. **dev分支执行了部署操作**
检查部署步骤的 `if` 判断条件，分支名称大小写、完整引用名不能写错。

5. **打包成功，但线上页面资源404**
优先检查项目base基础路径配置，二级路径部署必须填写仓库名称。

## 八、总结
这套CI/CD流水线把前端项目从代码提交到上线的流程标准化。开发人员不再手动打包、上传文件，把重复、容易出错的人工操作交给GitHub Actions自动执行。
分支策略实现开发环境校验、生产环境发布隔离，配合代码检查、单元测试作为质量门禁，降低上线风险。整套方案零服务器成本，适合个人项目、技术文档、小型前端演示站点。

> 扩展方向：如果后续需要部署到自有云服务器，只需要替换CD阶段，把gh-pages部署换成SSH远程服务器上传脚本，CI代码校验打包逻辑完全可以复用。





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
https://www.v-tianjin.com/user/6369
https://www.v-tianjin.com/user/8967
https://www.v-tianjin.com/user/3286
https://www.v-tianjin.com/user/6261
https://www.v-tianjin.com/user/8136
https://www.v-tianjin.com/user/5441
https://www.v-tianjin.com/user/24461
https://www.v-tianjin.com/user/3607
https://www.v-tianjin.com/user/9706
https://www.v-tianjin.com/user/5505
https://www.v-tianjin.com/user/4020
https://www.v-tianjin.com/user/6914
https://www.v-tianjin.com/user/7211
https://www.v-tianjin.com/user/2124
https://www.v-tianjin.com/user/6219
https://www.v-tianjin.com/user/2720
https://www.v-tianjin.com/user/3261
https://www.v-tianjin.com/user/3513
https://www.v-tianjin.com/user/1633
https://www.v-tianjin.com/user/6067
https://www.v-tianjin.com/user/8975
https://www.v-tianjin.com/user/5198
https://www.v-tianjin.com/user/5542
https://www.v-tianjin.com/user/3783
https://www.v-tianjin.com/user/8278
https://www.v-tianjin.com/user/1027
https://www.v-tianjin.com/user/3418
https://www.v-tianjin.com/user/5372
https://www.v-tianjin.com/user/9867
https://www.v-tianjin.com/user/8017
https://www.v-tianjin.com/user/1988
https://www.v-tianjin.com/user/1190
https://www.v-tianjin.com/user/7207
https://www.v-tianjin.com/user/8578
https://www.v-tianjin.com/user/1814
https://www.v-tianjin.com/user/7770
https://www.v-tianjin.com/user/4742
https://www.v-tianjin.com/user/1620/questions
https://www.v-tianjin.com/user/3082/follows
https://www.v-tianjin.com/user/1281/favorites
https://www.v-tianjin.com/user/7355/questions
https://www.v-tianjin.com/user/8708/follows
https://www.v-tianjin.com/user/5594/favorites
https://www.v-tianjin.com/user/77041/questions
https://www.v-tianjin.com/user/7577/follows
https://www.v-tianjin.com/user/9191/favorites
https://www.v-tianjin.com/user/3672/questions
https://www.v-tianjin.com/user/2939/follows
https://www.v-tianjin.com/user/4469/favorites
https://www.v-tianjin.com/user/4551/questions
https://www.v-tianjin.com/user/3457/follows
https://www.v-tianjin.com/user/3209/favorites
https://www.v-tianjin.com/user/6557/questions
https://www.v-tianjin.com/user/6755/follows
https://www.v-tianjin.com/user/1096/favorites
https://www.v-tianjin.com/user/3646/questions
https://www.v-tianjin.com/user/4221/follows
https://www.v-tianjin.com/user/3968/favorites
https://www.v-tianjin.com/user/3063/questions
https://www.v-tianjin.com/user/8738/follows
https://www.v-tianjin.com/user/1146/favorites
https://www.v-tianjin.com/user/4234/questions
https://www.v-tianjin.com/user/8069/follows
https://www.v-tianjin.com/user/1650/favorites
https://www.v-tianjin.com/user/92861/questions
https://www.v-tianjin.com/user/3491/follows
https://www.v-tianjin.com/user/1262/favorites
https://www.v-tianjin.com/user/4822/questions
https://www.v-tianjin.com/user/5488/follows
https://www.v-tianjin.com/user/5650/favorites
https://www.v-tianjin.com/user/6564/questions
https://www.v-tianjin.com/user/6380/follows
https://www.v-tianjin.com/user/5477/favorites
https://www.v-tianjin.com/user/5569/questions
https://www.v-tianjin.com/user/7952/follows
https://www.v-tianjin.com/user/5274/favorites
https://www.v-tianjin.com/user/9267/questions
https://www.v-tianjin.com/user/1191/follows
https://www.v-tianjin.com/user/3383/favorites
https://www.v-tianjin.com/user/3940/questions
https://www.v-tianjin.com/user/2971/follows
https://www.v-tianjin.com/user/2807/favorites
https://www.v-tianjin.com/user/2781/questions
https://www.v-tianjin.com/user/8533/follows
https://www.v-tianjin.com/user/6151/favorites
https://www.v-tianjin.com/user/45071/questions
https://www.v-tianjin.com/user/90441/follows
https://www.v-tianjin.com/user/3590/favorites
https://www.v-tianjin.com/user/6369/questions
https://www.v-tianjin.com/user/8967/follows
https://www.v-tianjin.com/user/3286/favorites
https://www.v-tianjin.com/user/6261/questions
https://www.v-tianjin.com/user/8136/follows
https://www.v-tianjin.com/user/5441/favorites
https://www.v-tianjin.com/user/24461/questions
https://www.v-tianjin.com/user/3607/follows
https://www.v-tianjin.com/user/9706/favorites
https://www.v-tianjin.com/user/5505/questions
https://www.v-tianjin.com/user/4020/follows
https://www.v-tianjin.com/user/6914/favorites
https://www.v-tianjin.com/user/7211/questions
https://www.v-tianjin.com/user/2124/follows
https://www.v-tianjin.com/user/6219/favorites
https://www.v-tianjin.com/user/2720/questions
https://www.v-tianjin.com/user/3261/follows
https://www.v-tianjin.com/user/3513/favorites
https://www.v-tianjin.com/user/1633/questions
https://www.v-tianjin.com/user/6067/follows
https://www.v-tianjin.com/user/8975/favorites
https://www.v-tianjin.com/user/5198/questions
https://www.v-tianjin.com/user/5542/follows
https://www.v-tianjin.com/user/3783/favorites
https://www.v-tianjin.com/user/8278/questions
https://www.v-tianjin.com/user/1027/follows
https://www.v-tianjin.com/user/3418/favorites
https://www.v-tianjin.com/user/5372/questions
https://www.v-tianjin.com/user/9867/follows
https://www.v-tianjin.com/user/8017/favorites
https://www.v-tianjin.com/user/1988/questions
https://www.v-tianjin.com/user/1190/follows
https://www.v-tianjin.com/user/7207/favorites
https://www.v-tianjin.com/user/8578/questions
https://www.v-tianjin.com/user/1814/follows
https://www.v-tianjin.com/user/7770/favorites
https://www.v-tianjin.com/user/4742/questions
https://www.v-tianjin.com/user/1620/follows
https://www.v-tianjin.com/user/3082/favorites
https://www.v-tianjin.com/user/1281/questions
https://www.v-tianjin.com/user/7355/follows
https://www.v-tianjin.com/user/8708/favorites
https://www.v-tianjin.com/user/5594/questions
https://www.v-tianjin.com/user/77041/follows
https://www.v-tianjin.com/user/7577/favorites
https://www.v-tianjin.com/user/9191/questions
https://www.v-tianjin.com/user/3672/follows
https://www.v-tianjin.com/user/2939/favorites
https://www.v-tianjin.com/user/4469/questions
https://www.v-tianjin.com/user/4551/follows
https://www.v-tianjin.com/user/3457/favorites
https://www.v-tianjin.com/user/3209/questions
https://www.v-tianjin.com/user/6557/follows
https://www.v-tianjin.com/user/6755/favorites
https://www.v-tianjin.com/user/1096/questions
https://www.v-tianjin.com/user/3646/follows
https://www.v-tianjin.com/user/4221/favorites
https://www.v-tianjin.com/user/3968/questions
https://www.v-tianjin.com/user/3063/follows
https://www.v-tianjin.com/user/8738/favorites
https://www.v-tianjin.com/user/1146/questions
https://www.v-tianjin.com/user/4234/follows
https://www.v-tianjin.com/user/8069/favorites
https://www.v-tianjin.com/user/1650/questions
https://www.v-tianjin.com/user/92861/follows
https://www.v-tianjin.com/user/3491/favorites
https://www.v-tianjin.com/user/1262/questions
https://www.v-tianjin.com/user/4822/follows
https://www.v-tianjin.com/user/5488/favorites
https://www.v-tianjin.com/user/5650/questions
https://www.v-tianjin.com/user/6564/follows
https://www.v-tianjin.com/user/6380/favorites
https://www.v-tianjin.com/user/5477/questions
https://www.v-tianjin.com/user/5569/follows
https://www.v-tianjin.com/user/7952/favorites
https://www.v-tianjin.com/user/5274/questions
https://www.v-tianjin.com/user/9267/follows
https://www.v-tianjin.com/user/1191/favorites
https://www.v-tianjin.com/user/3383/questions
https://www.v-tianjin.com/user/3940/follows
https://www.v-tianjin.com/user/2971/favorites
https://www.v-tianjin.com/user/2807/questions
https://www.v-tianjin.com/user/2781/follows
https://www.v-tianjin.com/user/8533/favorites
https://www.v-tianjin.com/user/6151/questions
https://www.v-tianjin.com/user/45071/follows
https://www.v-tianjin.com/user/90441/favorites
https://www.v-tianjin.com/user/3590/questions
https://www.v-tianjin.com/user/6369/follows
https://www.v-tianjin.com/user/8967/favorites
https://www.v-tianjin.com/user/3286/questions
https://www.v-tianjin.com/user/6261/follows
https://www.v-tianjin.com/user/8136/favorites
https://www.v-tianjin.com/user/5441/questions
https://www.v-tianjin.com/user/24461/follows
https://www.v-tianjin.com/user/3607/favorites
https://www.v-tianjin.com/user/9706/questions
https://www.v-tianjin.com/user/5505/follows
https://www.v-tianjin.com/user/4020/favorites
https://www.v-tianjin.com/user/6914/questions
https://www.v-tianjin.com/user/7211/follows
https://www.v-tianjin.com/user/2124/favorites
https://www.v-tianjin.com/user/6219/questions
https://www.v-tianjin.com/user/2720/follows
https://www.v-tianjin.com/user/3261/favorites
https://www.v-tianjin.com/user/3513/questions
https://www.v-tianjin.com/user/1633/follows
https://www.v-tianjin.com/user/6067/favorites
https://www.v-tianjin.com/user/8975/questions
https://www.v-tianjin.com/user/5198/follows
https://www.v-tianjin.com/user/5542/favorites
https://www.v-tianjin.com/user/3783/questions
https://www.v-tianjin.com/user/8278/follows
https://www.v-tianjin.com/user/1027/favorites
https://www.v-tianjin.com/user/3418/questions
https://www.v-tianjin.com/user/5372/follows
https://www.v-tianjin.com/user/9867/favorites
https://www.v-tianjin.com/user/8017/questions
https://www.v-tianjin.com/user/1988/follows
https://www.v-tianjin.com/user/1190/favorites
https://www.v-tianjin.com/user/7207/questions
https://www.v-tianjin.com/user/8578/follows
https://www.v-tianjin.com/user/1814/favorites
https://www.v-tianjin.com/user/7770/questions
https://www.v-tianjin.com/user/4742/follows
https://www.v-tianjin.com/user/1620/favorites
https://www.v-tianjin.com/user/3082/questions
https://www.v-tianjin.com/user/1281/follows
https://www.v-tianjin.com/user/7355/favorites
https://www.v-tianjin.com/user/8708/questions
https://www.v-tianjin.com/user/5594/follows
https://www.v-tianjin.com/user/77041/favorites
https://www.v-tianjin.com/user/7577/questions
https://www.v-tianjin.com/user/9191/follows
https://www.v-tianjin.com/user/3672/favorites
https://www.v-tianjin.com/user/2939/questions
https://www.v-tianjin.com/user/4469/follows
https://www.v-tianjin.com/user/4551/favorites
https://www.v-tianjin.com/user/3457/questions
https://www.v-tianjin.com/user/3209/follows
https://www.v-tianjin.com/user/6557/favorites
https://www.v-tianjin.com/user/6755/questions
https://www.v-tianjin.com/user/1096/follows
https://www.v-tianjin.com/user/3646/favorites
https://www.v-tianjin.com/user/4221/questions
https://www.v-tianjin.com/user/3968/follows
https://www.v-tianjin.com/user/3063/favorites
https://www.v-tianjin.com/user/8738/questions
https://www.v-tianjin.com/user/1146/follows
https://www.v-tianjin.com/user/4234/favorites
https://www.v-tianjin.com/user/8069/questions
https://www.v-tianjin.com/user/1650/follows
https://www.v-tianjin.com/user/92861/favorites
https://www.v-tianjin.com/user/3491/questions
https://www.v-tianjin.com/user/1262/follows
https://www.v-tianjin.com/user/4822/favorites
https://www.v-tianjin.com/user/5488/questions
https://www.v-tianjin.com/user/5650/follows
https://www.v-tianjin.com/user/6564/favorites
https://www.v-tianjin.com/user/6380/questions
https://www.v-tianjin.com/user/5477/follows
https://www.v-tianjin.com/user/5569/favorites
https://www.v-tianjin.com/user/7952/questions
https://www.v-tianjin.com/user/5274/follows
https://www.v-tianjin.com/user/9267/favorites
https://www.v-tianjin.com/user/1191/questions
https://www.v-tianjin.com/user/3383/follows
https://www.v-tianjin.com/user/3940/favorites
https://www.v-tianjin.com/user/2971/questions
https://www.v-tianjin.com/user/2807/follows
https://www.v-tianjin.com/user/2781/favorites
https://www.v-tianjin.com/user/8533/questions
https://www.v-tianjin.com/user/6151/follows
https://www.v-tianjin.com/user/45071/favorites
https://www.v-tianjin.com/user/90441/questions
https://www.v-tianjin.com/user/3590/follows
https://www.v-tianjin.com/user/6369/favorites
https://www.v-tianjin.com/user/8967/questions
https://www.v-tianjin.com/user/3286/follows
https://www.v-tianjin.com/user/6261/favorites
https://www.v-tianjin.com/user/8136/questions
https://www.v-tianjin.com/user/5441/follows
https://www.v-tianjin.com/user/24461/favorites
https://www.v-tianjin.com/user/3607/questions
https://www.v-tianjin.com/user/9706/follows
https://www.v-tianjin.com/user/5505/favorites
https://www.v-tianjin.com/user/4020/questions
https://www.v-tianjin.com/user/6914/follows
https://www.v-tianjin.com/user/7211/favorites
https://www.v-tianjin.com/user/2124/questions
https://www.v-tianjin.com/user/6219/follows
https://www.v-tianjin.com/user/2720/favorites
https://www.v-tianjin.com/user/3261/questions
https://www.v-tianjin.com/user/3513/follows
https://www.v-tianjin.com/user/1633/favorites
https://www.v-tianjin.com/user/6067/questions
https://www.v-tianjin.com/user/8975/follows
https://www.v-tianjin.com/user/5198/favorites
https://www.v-tianjin.com/user/5542/questions
https://www.v-tianjin.com/user/3783/follows
https://www.v-tianjin.com/user/8278/favorites
https://www.v-tianjin.com/user/1027/questions
https://www.v-tianjin.com/user/3418/follows
https://www.v-tianjin.com/user/5372/favorites
https://www.v-tianjin.com/user/9867/questions
https://www.v-tianjin.com/user/8017/follows
https://www.v-tianjin.com/user/1988/favorites
https://www.v-tianjin.com/user/1190/questions
https://www.v-tianjin.com/user/7207/follows
https://www.v-tianjin.com/user/8578/favorites
https://www.v-tianjin.com/user/1814/questions
https://www.v-tianjin.com/user/7770/follows
https://www.v-tianjin.com/user/4742/favorites
