# GitHub Actions 多环境部署：区分测试生产环境的工作流配置.md
## 前言
在前面的单分支部署教程中，我们直接把main分支打包发布到线上，这种方式只适合个人Demo。企业和正式项目一般会拆分**测试环境（dev）**和**生产环境（prod）**：开发人员提交代码到dev分支，自动部署到测试服务器/测试Pages；代码合并到main分支，才触发生产打包与发布。

多环境CI/CD的核心目标：**一套代码仓库，多套独立配置，隔离测试、生产资源，避免测环境代码误上线**。本文讲解两种主流实现方案：**分支驱动部署（推荐中小型项目）**、手动选择环境触发（大型项目版本发布），包含环境变量隔离、服务器密钥隔离、条件判断、环境保护规则，同时覆盖GitHub Pages和SSH部署到自有服务器两种场景。

> 适用场景
1. 前端SPA项目（React/Vite、CRA、Vue），私有/公开GitHub仓库
2. 需要dev测试环境、main生产环境分离
3. 两种发布目标：GitHub Pages静态站点 / 通过SSH发布到独立云服务器
> 前置准备
1. 仓库至少2个分支：`dev`开发测试分支，`main`主生产分支
2. 两套环境资源：测试服务器、生产服务器（或两套Pages站点）
3. 独立环境变量、独立部署凭证，测试和生产密钥不要混用

## 一、多环境设计思路
### 1. 分支映射规则（推荐）
- push到`dev`分支 → 打包，部署**测试环境**
- push到`main`分支 → 打包，部署**生产环境**
- PR合并：可以配置PR时仅执行构建校验、单元测试，**不执行部署**，防止未合并代码直接发布。

### 2. 环境隔离三要素
1. **部署目标隔离**：测试服务器IP/域名 和生产服务器完全分开
2. **环境变量隔离**：接口地址、埋点、功能开关，测试和生产两套变量，存放于GitHub Secrets
3. **权限隔离**：生产环境增加保护规则，禁止直接push到main分支，必须PR审核合并后才能触发生产部署

### 3. GitHub Environments 环境（可选高级能力）
GitHub支持创建Environment（环境），可以给生产环境配置**审批人**：流水线触发生产部署时，必须人工点击确认，才会执行发布，防止误合并代码直接上线。

## 二、仓库Secrets规划（核心，分开存储两套凭证）
进入仓库 `Settings → Secrets and variables → Actions`，添加下面变量：
```
# 测试环境
TEST_SSH_PRIVATE_KEY
TEST_SSH_HOST
TEST_SSH_USER
TEST_SSH_KNOWN_HOSTS
TEST_API_BASE_URL

# 生产环境
PROD_SSH_PRIVATE_KEY
PROD_SSH_HOST
PROD_SSH_USER
PROD_SSH_KNOWN_HOSTS
PROD_API_BASE_URL
```
> 原则：测试、生产密钥完全独立，就算测试凭证泄露，也无法访问生产服务器。

## 三、方案1：分支自动触发部署（最常用）
文件路径：`.github/workflows/multi-env-deploy.yml`
逻辑：根据当前触发分支，自动选择对应环境变量与部署目标。
```yaml
name: 多环境自动部署
on:
  push:
    branches: [ dev, main ]
  pull_request:
    branches: [ dev, main ]

permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    # PR阶段只做构建，不部署；只有push才执行部署
    if: github.event_name == 'push' || github.event_name == 'pull_request'
    environment:
      # 绑定GitHub环境，dev分支使用test环境，main使用prod环境
      name: ${{ github.ref == 'refs/heads/dev' && 'test' || github.ref == 'refs/heads/main' && 'prod' }}
    steps:
      - name: 拉取源码
        uses: actions/checkout@v4

      - name: 设置Node环境
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      # 根据分支注入不同环境变量
      - name: 注入环境变量
        run: |
          if [[ $GITHUB_REF == refs/heads/dev ]]; then
            echo "VITE_API_BASE=${{ secrets.TEST_API_BASE_URL }}" >> $GITHUB_ENV
            echo "ENV_NAME=test" >> $GITHUB_ENV
          elif [[ $GITHUB_REF == refs/heads/main ]]; then
            echo "VITE_API_BASE=${{ secrets.PROD_API_BASE_URL }}" >> $GITHUB_ENV
            echo "ENV_NAME=prod" >> $GITHUB_ENV
          fi

      - name: 安装依赖
        run: npm install --registry=shturl.cc/UkE9zCwxtaLTGOUYrO8K

      - name: 打包构建
        run: npm run build

      # 条件判断：dev分支部署到测试服务器
      - name: 部署至测试服务器
        if: github.ref == 'refs/heads/dev'
        uses: easingthemes/ssh-deploy@v5.0.3
        env:
          SSH_PRIVATE_KEY: ${{ secrets.TEST_SSH_PRIVATE_KEY }}
          REMOTE_HOST: ${{ secrets.TEST_SSH_HOST }}
          REMOTE_USER: ${{ secrets.TEST_SSH_USER }}
          SSH_KNOWN_HOSTS: ${{ secrets.TEST_SSH_KNOWN_HOSTS }}
          SOURCE: "./dist/"
          TARGET: "/data/www/test-site"
          ARGS: "-avzr --exclude .git"

      # 条件判断：main分支部署生产服务器
      - name: 部署至生产服务器
        if: github.ref == 'refs/heads/main'
        uses: easingthemes/ssh-deploy@v5.0.3
        env:
          SSH_PRIVATE_KEY: ${{ secrets.PROD_SSH_PRIVATE_KEY }}
          REMOTE_HOST: ${{ secrets.PROD_SSH_HOST }}
          REMOTE_USER: ${{ secrets.PROD_SSH_USER }}
          SSH_KNOWN_HOSTS: ${{ secrets.PROD_SSH_KNOWN_HOSTS }}
          SOURCE: "./dist/"
          TARGET: "/data/www/prod-site"
          ARGS: "-avzr --delete --exclude .git"

      # 远程后置脚本，重载Nginx
      - name: 远程执行部署脚本
        if: github.ref == 'refs/heads/dev' || github.ref == 'refs/heads/main'
        uses: appleboy/ssh-action@v1.2.5
        with:
          host: ${{ github.ref == 'refs/heads/dev' ? secrets.TEST_SSH_HOST : secrets.PROD_SSH_HOST }}
          username: ${{ github.ref == 'refs/heads/dev' ? secrets.TEST_SSH_USER : secrets.PROD_SSH_USER }}
          key: ${{ github.ref == 'refs/heads/dev' ? secrets.TEST_SSH_PRIVATE_KEY : secrets.PROD_SSH_PRIVATE_KEY }}
          script: |
            nginx -t
            systemctl reload nginx
            echo "✅ ${{ env.ENV_NAME }}环境部署完成"
```

### 配套：GitHub Pages版本（多环境Pages）
如果你使用GitHub Pages而不是SSH服务器，可以改成peaceiris/actions-gh-pages，dev分支部署到测试仓库Pages或者不同子路径。
```yaml
      - name: 部署到Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          destination_dir: ${{ env.ENV_NAME }}
```

## 四、方案2：手动选择环境触发（生产发布推荐，人工审批）
适合正式版本发布，不随代码push自动上线；开发者在Actions页面手动触发，下拉框选择test/prod环境，**生产环境增加人工审批节点**。
```yaml
name: 手动触发多环境发布
on:
  workflow_dispatch:
    inputs:
      deploy_env:
        description: 选择部署环境
        type: choice
        required: true
        options:
          - test
          - prod
        default: test

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.event.inputs.deploy_env }}
    steps:
      - name: 拉取源码
        uses: actions/checkout@v4

      - name: 环境变量注入
        run: |
          if [[ ${{ github.event.inputs.deploy_env }} == "test" ]]; then
            echo "VITE_API_BASE=${{ secrets.TEST_API_BASE_URL }}" >> $GITHUB_ENV
          else
            echo "VITE_API_BASE=${{ secrets.PROD_API_BASE_URL }}" >> $GITHUB_ENV
          fi
```
> 使用方式：仓库Actions页面 → Run workflow，下拉选择环境。

## 五、配置GitHub Environment 环境审批（生产保护）
1. 仓库页面 → Settings → Environments → New environment，新建`test`、`prod`两个环境。
2. 进入prod环境配置：
   - Required reviewers：添加审批人，流水线触发生产部署时，需要指定人员点击approve才能继续执行。
   - Deployment branches：限制仅main分支可以发布到prod环境，其他分支禁止发布。
   - 可选：Wait timer，设置等待时间。
> 这是防止误上线最重要的安全屏障，多人协作项目强烈开启。

## 六、前端项目环境变量使用说明
以Vite为例，打包读取`VITE_API_BASE`：
```js
// .env.development（本地开发）
VITE_API_BASE=shturl.cc/DjvLNsvhFSr0x
// .env.production（本地生产打包）
VITE_API_BASE=shturl.cc/c97JfZSyUTyb8K
```
> ⚠️ 注意：
> 1. CI流水线注入的环境变量优先级高于项目内.env文件，CI打包会覆盖本地.env配置，适合线上环境切换。
> 2. 前端环境变量打包后嵌入静态页面，**禁止存放密钥、数据库账号**。
> 3. CRA项目环境变量前缀为`REACT_APP_`，不能混用Vite的VITE_前缀。

## 七、多环境踩坑点
### 1. 分支判断写错，环境变量加载错乱
`github.ref`必须写全引用 `refs/heads/dev`，只写dev会匹配失败，导致变量为空。

### 2. 测试/生产服务器目录混淆
测试部署目录 `/data/www/test-site`，生产`/data/www/prod-site`，**绝对不要共用同一个目录**，防止测试代码覆盖生产文件。

### 3. 生产环境rsync --delete风险
测试环境建议去掉`--delete`，生产环境确认路径无误后开启；一旦目标目录配置错误，会清空服务器文件。

### 4. 忘记分支保护，代码直接push进main
在仓库设置开启分支保护规则：main分支禁止直接push，必须PR+Code Review才能合并，从源头减少脏代码进入生产分支。

### 5. 缓存跨环境污染
如果不同环境打包产物差异大，缓存key可以带上环境名称，避免测试环境缓存影响生产打包。
```yaml
cache:
  path: ~/.npm
  key: ${{ runner.os }}-${{ github.event.inputs.deploy_env }}-${{ hashFiles('package-lock.json') }}
```

### 6. 静态资源路径、域名差异
测试、生产域名不同，Vite base或者CRA homepage要按环境动态配置，可以在打包脚本中根据`ENV_NAME`动态修改配置文件。

## 八、扩展优化
1. **部署回滚**：每次发布前远程脚本备份网站目录，保存版本包，一键回滚到上一个版本。
2. **部署通知**：部署成功/失败推送企业微信/钉钉消息，标注是测试环境还是生产环境。
3. **制品归档**：打包产物上传到构建制品，保留历史版本，方便问题排查。
4. **Lint+单元测试前置**：不管测试还是生产，打包前执行代码校验，校验失败直接终止流水线，不进行部署。
5. 资源监控：部署后自动调用接口做冒烟测试，校验页面接口可用性，发现异常触发告警。

## 总结
多环境CI的核心是**隔离**：分支隔离、环境变量隔离、服务器资源隔离，再配合GitHub Environment人工审批，形成完整上线防护。
- 小型项目：分支自动触发，dev测、main上线，简单高效；
- 正式业务项目：推荐手动触发+生产审批模式，避免代码合并后直接发布。
> 开发提交代码到dev，自动部署测试环境，测试人员验证通过后，PR合并main，触发生产打包发布。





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
