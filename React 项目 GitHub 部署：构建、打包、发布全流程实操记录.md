# React 项目 GitHub 部署：构建、打包、发布全流程实操记录.md

## 前言

React 单页应用（SPA）开发完成后，很多开发者本地 `npm run build` 打包成功，一上传到线上就出现页面空白、资源404、路由刷新404等问题。手动打包上传的方式，每次迭代都需要本地执行打包、拷贝产物，多人协作时还会出现本地环境不一致、打包产物差异的问题。

本文基于 GitHub Actions 实现 React 项目自动化部署，覆盖两种主流React项目：**CRA（Create React App）** 和 **Vite+React**，完整讲解仓库配置、项目打包参数、工作流编写、路由兼容处理、自定义域名配置，以及SPA部署最头疼的刷新404问题。代码Push触发CI流水线，自动拉取源码、安装依赖、执行打包，发布到GitHub Pages，适合项目演示站点、个人Demo、前端作品集。

> 
> 前置条件

1. GitHub账号，新建仓库存放React项目代码（公开仓库最佳）
2. 本地Node环境，项目可正常运行，打包命令执行无报错
3. Git环境，本地代码可以正常push到远程仓库

> 
> 区分：CRA打包输出目录为`build`；Vite+React打包输出目录为`dist`，这是配置中最容易踩坑的点。

## 一、React项目前置配置（打包路径核心）

GitHub Pages默认地址格式：`https://用户名.github.io/仓库名`，属于二级子路径。如果不配置基础路径，打包后的静态资源会使用绝对路径，访问页面直接空白，JS/CSS全部404。

### 场景1：CRA（Create React App）项目

修改`package.json`，增加`homepage`字段：

```
{
  "name": "react-demo",
  "version": "0.1.0",
  "homepage": "https://你的用户名.github.io/仓库名",
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
```

> 
> 如果后续绑定独立自定义域名，可以直接改为`"homepage": "./"`，使用相对路径。

### 场景2：Vite + React项目

修改`vite.config.js`，配置`base`：

```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: '/仓库名/',
  plugins: [react()],
})
```

> 
> 自定义域名场景：`base: './'`

## 二、React路由提前处理（SPA刷新404核心坑）

React Router的`BrowserRouter`使用HTML5 history模式，GitHub Pages不支持服务端路由重定向，直接访问子路由、刷新页面就返回404。提供两种解决方案。

### 方案A：HashRouter（简单推荐，Demo首选）

URL会带有`#`，`#`后面的路由交给前端JS处理，服务器不会解析，刷新不会404。

```
import { HashRouter as Router, Routes, Route } from 'react-router-dom'

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </Router>
  )
}
```

### 方案B：保留BrowserRouter，404.html兜底（干净URL）

不想URL带`#`，就需要打包后把`index.html`复制一份命名为`404.html`，GitHub Pages遇到不存在路径返回404.html，前端继续接管路由。
在打包脚本增加复制文件逻辑，或者在GitHub Actions打包阶段执行复制命令。

```
# CRA打包后复制
cp build/index.html build/404.html
# Vite React打包后复制
cp dist/index.html dist/404.html
```

> 
> 注意：搜索引擎会识别状态码为404，对SEO不友好，适合演示项目。

## 三、GitHub仓库Pages基础设置

1. 进入仓库`Settings` → `Pages`
2. Build and deployment 中的Source选择 **GitHub Actions**
3. Settings → Actions → General，拉到底部Workflow permissions，选择 **Read and write permissions**，保存。

> 
> 权限不开启，Actions无法推送打包产物到gh-pages分支，部署直接报错。

## 四、编写GitHub Actions工作流

在项目根目录新建文件夹 `.github/workflows`，新建`react-deploy.yml`。

### 版本1：CRA项目完整yml（打包输出build文件夹）

```
name: CRA React项目自动部署
on:
  push:
    branches: [ main ]

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 拉取源码
        uses: actions/checkout@v4

      - name: 设置Node环境
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: 安装依赖，国内镜像加速
        run: npm install --registry=https://registry.npmmirror.com

      - name: 执行打包
        run: npm run build
      
      # 解决BrowserRouter刷新404，复制index.html为404.html
      - name: 生成404兜底页面
        run: cp build/index.html build/404.html

      - name: 部署build目录到gh-pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./build
```

### 版本2：Vite+React项目yml（打包输出dist文件夹）

```
name: Vite React自动部署
on:
  push:
    branches: [ main ]

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 拉取源码
        uses: actions/checkout@v4

      - name: 配置Node
        uses: actions/setup-node@v4
        with:
          node-version:20
          cache: 'npm'

      - name: 安装依赖
        run: npm install --registry=https://registry.npmmirror.com

      - name: Vite打包
        run: npm run build
      
      - name: 复制404页面，解决路由刷新404
        run: cp dist/index.html dist/404.html

      - name: 部署dist目录
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### 配置解读

1. `on.push.branches: [main]`：只有推送到main分支才触发部署；如果主分支名是master，替换为master
2. `cache: 'npm'`：缓存node_modules，减少每次CI依赖下载时间
3. `cp index.html 404.html`：仅使用BrowserRouter时需要，HashRouter可以删除该步骤
4. `peaceiris/actions-gh-pages@v4`：自动创建/更新gh-pages分支，把publish_dir目录静态文件推送上去
5. `GITHUB_TOKEN`：GitHub自动注入，无需手动创建密钥。

## 五、提交代码，触发流水线部署

```
git add .github/workflows/react-deploy.yml
git commit -m "feat: 新增React项目GitHub Actions自动部署配置"
git push origin main
```

推送完成，打开仓库顶部`Actions`标签，查看流水线执行日志：

- ✅绿色：构建部署成功，访问 `https://用户名.github.io/仓库名`
- ❌红色：任务失败，展开日志定位错误，常见为依赖安装失败、打包报错、权限不足。

> 
> 首次部署完成后，会自动生成gh-pages分支，不要手动修改这个分支文件，下一次push会覆盖。

## 六、进阶：绑定自定义域名

1. 在项目public目录新建`CNAME`文件，**无后缀**，写入你的域名，例如`demo.xxx.com`，不要http、不要多余换行。
2. 域名服务商添加CNAME解析，主机记录demo，指向`用户名.github.io`
3. 仓库Settings-Pages填入自定义域名，等待DNS解析生效，勾选Enforce HTTPS开启强制HTTPS。

> 
> ⚠️ 重点：CNAME文件放在public目录，打包后会自动复制到build/dist产物目录，否则下次部署会丢失域名配置。
> CRA：public目录文件直接复制到build；Vite：public目录直接复制到dist。

## 七、本地验证打包产物（上线前必做）

CI打包和本地打包环境存在差异，上线前本地预览：

```
# CRA
npm run build
npx serve -s build

# Vite React
npm run build
npx serve dist
```

打开本地预览地址，测试页面跳转、路由刷新，确认样式、图片、接口请求全部正常，再提交代码触发流水线。

> 
> serve是静态文件预览工具，安装：`npm install -g serve`

## 八、高频问题排查

### 问题1：部署成功，页面空白，控制台报js/css 404

- CRA：检查package.json homepage配置，仓库名、用户名大小写不能错
- Vite React：vite.config.js中base路径`/仓库名/`，末尾斜杠不可少

> 
> 二级路径部署，资源路径必须是相对路径，绝对路径会直接404。

### 问题2：首页正常，路由页面刷新404

- 使用BrowserRouter：确认Actions打包步骤执行cp复制404.html；
- 快速方案：替换为HashRouter，简单稳定，适合Demo项目。

### 问题3：npm install超时，依赖下载失败

已经配置npmmirror镜像，如果仍然超时，可以在install命令增加超时参数，或者使用pnpm。

```
run: npm install --registry=https://registry.npmmirror.com --timeout=120000
```

### 问题4：Actions打包成功，但是gh-pages分支没有文件

检查仓库Workflow权限，开启读写权限；yml文件permissions配置齐全；确认publish_dir目录名称，CRA是build，Vite是dist，写反直接部署空目录。

### 问题5：静态图片、资源加载失败

图片资源推荐使用`import`引入，或者放置在public目录；不要写死`/assets/xxx.png`绝对路径，改用相对路径。

### 问题6：环境变量失效

React项目中，CRA以`REACT_APP_`开头、Vite以`VITE_`开头的环境变量，打包阶段注入；**不要存放后端密钥、token，打包后全部暴露在前端代码**。

## 九、扩展优化方案

1. **增加ESLint代码校验**：打包前执行`npm run lint`，代码错误直接终止流水线，不执行打包发布。
2. **单元测试**：增加`npm run test`，测试不通过禁止打包上线。
3. **多分支策略**：dev分支仅做打包校验，main分支才执行部署，实现开发/生产环境隔离。
4. **部署通知**：部署成功/失败推送企业微信、钉钉消息通知。
5. **产物压缩**：打包阶段开启gzip，减少静态资源体积，优化页面加载速度。

## 总结

React SPA项目部署到GitHub Pages，核心难点不是CI配置，而是**基础路径配置**和**前端路由刷新404**两个问题。CRA依靠package.json的homepage，Vite依靠vite.config.js的base来处理静态资源路径；路由根据项目需求选择HashRouter或者404.html兜底方案。

配置好GitHub Actions流水线之后，后续只需要专注业务开发，正常git push提交代码，流水线自动完成依赖安装、打包、发布。整套方案零服务器成本，非常适合React Demo、作品集、前端项目演示页面。

> 
> 提示：GitHub Pages适合静态SPA项目；如果项目后端接口存在跨域，需要后端配置CORS，或者使用代理方案。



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
