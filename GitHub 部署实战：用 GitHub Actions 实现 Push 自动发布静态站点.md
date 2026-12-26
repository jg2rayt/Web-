# GitHub 部署实战：用 GitHub Actions 实现 Push 自动发布静态站点.md
## 前言
静态站点是开发者最常用的线上载体，个人博客、项目文档、产品演示页都属于这类。传统部署方式大多是本地打包后，手动将构建产物上传到 GitHub Pages，每次修改代码都要重复：`拉代码 → 本地打包 → 复制dist文件 → 提交产物`，流程繁琐，一旦忘记打包或者漏传文件，线上页面就会出现资源缺失、版本不一致的问题。

GitHub Actions 是 GitHub 内置的持续集成/持续部署（CI/CD）工具，**无需额外服务器、不用第三方CI平台**，只要向仓库 Push 代码，就能自动触发任务：安装依赖、打包项目、部署静态资源到 GitHub Pages。本文完整落地这套自动化流程，包含仓库配置、工作流编写、域名HTTPS、常见故障排查，Vue/React/Hugo/Hexo 等静态项目均可参考。

> 前置条件
> 1. 拥有 GitHub 账号，新建代码仓库（可以是公开仓库，私有仓库部署Pages有额度限制）
> 2. 本地静态项目：Vue、React、VitePress、Hugo 等，打包命令能正常生成 `dist` 目录
> 3. Git 环境，本地可以正常提交代码到 GitHub

## 一、开启仓库 Pages 基础配置
这一步是部署的基础，很多新手直接写 Actions 配置，最后部署失败，根源就是 Pages 分支没有配置。

1. 打开你的 GitHub 仓库，点击顶部 `Settings`（设置）
2. 在左侧菜单找到 `Pages` 选项
3. 在 Build and deployment（构建与部署）区域：
   - Source（来源）选择：**GitHub Actions**（旧版本会有分支选项，这里我们使用Actions自动构建，直接选GitHub Actions）
> 旧方案：从分支部署，需要手动提交dist；新方案 Actions 自动构建，不需要把打包产物提交到源码分支，源码仓库保持干净。

> 权限说明：仓库需要开启读写权限，后面Actions才能提交构建后的静态文件。
> 进入仓库 Settings → Actions → General，拉到最下方 `Workflow permissions`，选择 **Read and write permissions**，保存。
> 这一步至关重要！如果是只读权限，Actions 无法推送构建产物，部署任务会报错。

## 二、理解 GitHub Actions 工作流基础
GitHub Actions 的核心配置文件存放在仓库目录 `.github/workflows/` 下，后缀为 `.yml`。
- 每一个yml文件代表一条工作流（workflow）
- `on`：触发条件，我们配置 `push`，只要推送到指定分支就自动执行
- `jobs`：任务组，一个工作流可以包含多个任务
- `runs-on`：运行环境，一般使用 `ubuntu-latest` Ubuntu虚拟机
- `steps`：任务步骤，按顺序执行：拉取源码 → 安装Node环境 → 安装依赖 → 打包 → 部署静态文件

> 目录创建：在项目根目录新建文件夹，路径完整为 `.github/workflows/`，新建文件 `deploy.yml`

## 三、编写完整 deploy.yml 工作流配置
下面是通用静态站点配置，适用于 Vite、Vue、React 项目，打包输出目录为 `dist`。
```yaml
name: 自动部署静态站点
# 触发条件：向main分支push代码时触发
on:
  push:
    branches: [ main ]

# 权限配置
permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # 步骤1：拉取仓库源码
      - name: Checkout 源码
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # 步骤2：配置Node.js环境，根据项目选择版本，这里用Node 20
      - name: 配置Node环境
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      # 步骤3：安装依赖
      - name: 安装项目依赖
        run: npm install

      # 步骤4：打包项目生成dist静态文件
      - name: 构建打包
        run: npm run build

      # 步骤5：部署dist目录到GitHub Pages
      - name: 部署静态资源
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### 配置简单解读
1. `on.push.branches: [main]`：只有 push 到 main 分支才会触发部署；如果你主分支名字是 master，改成 `master`
2. `actions/checkout@v4`：官方action，作用是把代码拉到CI服务器
3. `actions/setup-node@v4`：安装Node，npm/yarn/pnpm项目都可以，pnpm可以替换安装命令
4. `npm run build`：对应你项目package.json里的打包脚本，Vite默认就是build
5. `peaceiris/actions-gh-pages@v4`：社区成熟的部署Action，自动把`publish_dir`指定的文件夹，推送到 `gh-pages` 分支，GitHub Pages 会读取这个分支作为网站资源
6. `${{ secrets.GITHUB_TOKEN }}`：**不需要手动创建密钥**，GitHub会自动注入，用于当前仓库的读写，仅限当前仓库使用。

> 如果是Hugo/Hexo博客项目，只需要替换构建步骤，不用Node安装，直接使用对应Hugo Action即可。

## 四、本地提交代码，触发自动化部署
1. 将 `.github/workflows/deploy.yml` 添加到本地项目
```bash
git add .github/workflows/deploy.yml
git commit -m "feat: 添加GitHub Actions自动部署配置"
git push origin main
```
2. 推送代码后，打开GitHub仓库，点击顶部 `Actions` 标签页
3. 此时列表会出现刚刚触发的工作流任务，点击进入可以实时查看日志：
   - 绿色✅：任务执行成功
   - 红色❌：任务失败，点击展开步骤查看报错信息

任务执行成功之后，访问地址格式：`https://你的用户名.github.io/仓库名`，即可打开静态站点。

## 五、进阶：绑定自定义域名 + HTTPS
很多场景不想使用 `xxx.github.io` 二级域名，需要绑定自己的域名。
### 1. 项目根目录新建 `CNAME` 文件
文件内只写你的域名，例如：`blog.example.com`，**不要加https，不要换行多余内容**，提交到源码仓库。
> CNAME文件会被打包到dist目录，部署时同步上传到gh-pages分支。

### 2. 域名解析配置
前往域名服务商后台，添加CNAME解析记录：
- 主机记录：`blog`
- 记录类型：CNAME
- 记录值：`你的用户名.github.io`
等待解析生效（一般几分钟到24小时）。

### 3. GitHub Pages 开启HTTPS
回到仓库 Settings → Pages，勾选 `Enforce HTTPS`，强制跳转HTTPS。
> 注意：域名解析生效后，这个选项才可以勾选。

## 六、高频踩坑问题排查
### 问题1：Actions 权限不足，推送gh-pages分支失败
报错信息类似 `Permission denied`
- 检查仓库Workflow权限是否设置为读写权限（前文一章节）
- yml配置头部 `permissions` 字段补齐 `contents: write`

### 问题2：页面空白，控制台404资源找不到
**最常见原因：资源引用路径错误**
Vue/Vite项目打包默认是绝对路径，部署在 `xxx.github.io/仓库名` 二级路径下，静态资源路径会找不到。
解决方案：修改项目打包配置，设置基础路径。
Vite项目 `vite.config.js`
```js
export default defineConfig({
  base: '/仓库名/'
})
```
> 如果使用自定义域名，base设置为 `./` 或者 `/` 即可。

### 问题3：npm install 依赖安装失败
CI环境网络问题，可以切换镜像源：
```bash
run: npm install --registry=https://registry.npmmirror.com
```

### 问题4：gh-pages分支不会自动创建
第一次成功执行部署Action之后，会自动生成gh-pages分支，不需要手动新建。如果手动删除gh-pages分支，下一次push会重新生成。

### 问题5：工作流不触发
- 检查yml文件缩进！YAML对空格缩进极其敏感，缩进错误直接工作流不识别
- 确认push的分支名称和yml中 `branches` 配置一致（main/master区分）
- 文件名后缀必须 `.yml`，不能写成yaml大写或者其他格式

## 七、扩展优化方案
1. **多分支区分环境**：开发分支push只做代码构建校验，不部署；main分支push才打包上线，实现测试/生产隔离。
2. **缓存node_modules**：在Action中增加缓存步骤，减少每次安装依赖耗时，提升构建速度。
3. **打包产物压缩**：构建阶段开启gzip压缩，减少静态资源体积，提升页面加载速度。
4. **部署通知**：集成钉钉/企业微信机器人，部署成功或失败自动推送消息提醒。

## 结尾
这套 GitHub Actions 自动部署方案，把静态站点上线流程完全自动化。后续开发只需要专注写业务代码，`git push` 之后，CI自动完成打包与发布。
对比传统手动上传、第三方静态托管服务，GitHub部署零服务器成本，配置一次永久生效，非常适合个人博客、项目演示页面、技术文档站点。

> 小提示：私有仓库的GitHub Pages有流量限制，如果站点访问量较大，建议迁移到Cloudflare Pages、Vercel等托管平台，工作流思路基本一致。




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
