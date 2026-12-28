# GitHub 部署避坑清单：常见构建失败、资源404、缓存问题排查.md

## 前言

前面我们实操了 GitHub Pages、私有仓库SSH部署、React项目自动化发布，很多人在配置 GitHub Actions 流水线时，经常遇到一类现象：本地打包一切正常，一推到 GitHub Actions 就报错；流水线显示部署成功，线上页面却空白、图片/JS报404；改完代码上线，浏览器看到的还是旧页面。

这些问题并非代码Bug，大多是CI环境差异、路径配置、缓存策略、仓库权限、产物目录混淆导致。本文整理实战高频故障，按**构建失败、资源404、缓存相关、权限与部署产物异常**四大类，给出现象、根因、可直接落地的排查步骤，作为GitHub自动化部署常备排查手册。

> 
> 适用范围：GitHub Pages + Actions、私有仓库SSH远程服务器部署，CRA、Vite React/Vue等前端SPA项目。

## 一、构建阶段失败：Actions打包报错（本地正常，CI翻车）

本地能`npm run build`，流水线执行build失败，是最常见的第一类问题。CI虚拟机是全新纯净Ubuntu环境，和本机系统、全局包、环境变量完全不同。

### 1. 依赖安装超时 / npm install 卡住

**现象**：`npm install`长时间无响应，最终超时终止，报network timeout。
**根因**：国外源访问慢，网络波动；package-lock.json冲突；node版本不匹配。
**解决方案**

1. 使用国内镜像源，替换registry为npmmirror

```
npm install --registry=https://registry.npmmirror.com
```

2. 增加超时时间

```
npm install --timeout=120000
```

3. 锁定Node版本，本地Node和Actions配置版本保持一致；不要直接写`node-version: latest`。
4. 缓存依赖，减少重复下载，yml中配置`cache: 'npm'`。

> 
> 踩坑提醒：pnpm/yarn项目，缓存配置写法不一样，混用npm和pnpm会破坏lock文件。

### 2. Node版本不兼容，API废弃、语法报错

**现象**：本地Node18打包正常，CI用Node22直接报错，出现废弃API、ESM/CJS模块冲突。
**根因**：package.json engines限制、部分旧库不支持高版本Node。
**排查**：查看package.json `engines`字段，actions/setup-node指定和本地完全一致的版本。

### 3. 缺少系统依赖，原生模块编译失败

**现象**：安装依赖时node-gyp报错，node-sass、sharp等原生包编译失败。
**根因**：Ubuntu虚拟机缺少python、build-essential。
**修复脚本（加到Actions步骤）**

```
sudo apt-get update
sudo apt-get install python3 build-essential
```

备选方案：项目升级到sass（替换node-sass），减少原生编译依赖。

### 4. 环境变量缺失，打包中断

**现象**：本地`.env`文件存在，CI打包直接提示变量undefined。
**根因**：.env不会提交到git，Actions环境没有注入对应变量。
**修复**

1. 前端打包阶段需要的环境变量，在仓库Settings-Secrets中定义。
2. yml文件中`env`节点读取secrets注入。

> 
> ⚠️ 重要：前端环境变量打包后会被打包进静态代码，**不能存放密钥、数据库密码、后端token**。

### 5. ESLint/类型校验阻断构建

**现象**：CI打包报lint/ts类型错误，但是本地没报错。
**根因**：本地IDE自动修复，或者本地没有开启严格校验；CI脚本中`npm run build`包含lint。
**方案**

- 开发环境：可以单独拆分`npm run lint`作为前置步骤，校验失败终止流水线，禁止发布。
- 紧急上线：临时移除build脚本里的lint校验，优先打包。

## 二、部署成功页面可访问，静态资源404（JS、CSS、图片、字体）

流水线绿色成功，首页空白，F12控制台看network面板，js/css/assets资源404，是SPA部署最高频问题。

### 1. 基础路径配置错误（头号元凶）

**现象**：index.html加载成功，所有资源请求地址为`/static/xxx.js`，服务器去根目录查找资源。
**根因**

- CRA：缺少`homepage`配置；
- Vite项目：vite.config中base没有配置二级路径；

> 
> GitHub Pages二级地址：`xxx.github.io/repo-name`，资源路径不是网站根路径。

**修复**
CRA，package.json：

```
"homepage": "https://用户名.github.io/仓库名"
```

Vite，vite.config.js

```
base: '/仓库名/'
```

自定义域名场景，统一设置相对路径：`base: './'`

### 2. 产物目录混淆：build 和 dist 写反

**现象**：部署成功，打开页面是空白，查看gh-pages分支，里面没有打包后的js文件，只有源码。
**根因**：CRA打包输出`build`，Vite输出`dist`；yml中`publish_dir`写错目录。

> 
> 很多新手直接复制别人的yml，不修改publish_dir，把源码目录上传，而不是打包产物。

### 3. 静态资源引用路径错误（public目录、图片）

**现象**：页面框架加载成功，图片/字体404。

- ❌ 错误写法：`<img src="/images/logo.png">`绝对路径，二级站点会访问根目录。
- ✅ 推荐：使用import导入资源，或者使用相对路径。

> 
> public目录资源，CRA/Vite会原样复制到打包产物，路径规则和base保持一致。

### 4. CNAME文件丢失，自定义域名部署失效

**现象**：每次重新部署后，自定义域名失效，Pages自动切回默认github.io域名。
**根因**：CNAME文件放在项目根目录，不是public目录，打包不会复制到产物。
✅ 正确做法：CNAME文件放在`public/CNAME`，打包后自动复制到dist/build目录。

## 三、路由问题：首页正常，刷新子页面404

不属于静态资源404，但是大量开发者混淆，一并放入排查清单。
**现象**：首页打开正常，点击路由跳转正常；刷新子页面直接返回404。
根因：BrowserRouter history模式，GitHub Pages/普通静态服务器没有服务端重定向。
两种方案：

1. HashRouter：URL带`#`，前端接管路由，最简单稳定，适合Demo。
2. 复制index.html为404.html：打包阶段执行`cp index.html 404.html`，静态服务器404时返回该页面。

> 
> 缺点：浏览器状态码是404，不利于SEO，仅适合演示项目。

## 四、浏览器/CDN缓存问题：代码更新推送后，线上还是旧页面

流水线部署成功，但是访问网站，页面内容不变，清浏览器缓存才看到新代码。

### 1. 静态资源缓存策略（js/css长期缓存）

**现象**：修改业务代码，重新部署，浏览器加载旧的chunk js文件。
原理：打包生成带hash后缀的资源文件`app.xxxxhash.js`，index.html是入口。

- 正常：打包后index.html更新，浏览器读取新index.html，加载带新hash的js；
- 异常：index.html被强缓存。

**解决方案**

1. Nginx配置：index.html设置不缓存，静态chunk文件开启长期缓存。

```
location ~* \.(html)$ {
    add_header Cache-Control no-cache;
}
location ~* \.(js|css|png|jpg)$ {
    add_header Cache-Control public,max-age=31536000;
}
```

> 
> GitHub Pages自带缓存，无法自定义Nginx配置，可以在url加版本参数辅助。

### 2. GitHub Actions缓存陷阱：node_modules缓存污染

**现象**：修改package.json依赖，但是CI依然使用旧缓存包，本地新依赖，CI还是旧版本。
根因：`actions/cache`缓存node_modules，lock文件没变就复用缓存，部分场景依赖不会升级。
排查手段：在Actions页面手动清除缓存；或者修改缓存key，强制重建。

```
cache:
  path: ~/.npm
  key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
```

缓存key绑定lock文件，lock变更自动重新下载依赖，避免缓存污染。

### 3. gh-pages分支旧文件缓存，残留垃圾文件

**现象**：旧的js文件还在gh-pages分支，新旧资源混杂。
peaceiris/actions-gh-pages默认会清理分支旧文件；如果手动修改gh-pages分支文件，下次部署会覆盖。

> 
> 禁止手动修改gh-pages分支代码，所有产物由流水线生成。

### 4. DNS缓存（自定义域名场景）

**现象**：域名刚修改解析，长时间访问旧站点。
排查：使用nslookup检测解析结果，等待TTL过期。

## 五、权限、密钥、SSH部署类坑（私有仓库远程服务器部署）

### 1. Secrets密钥复制不全，换行丢失

现象：SSH部署时报Permission denied (publickey)。
根因：私钥复制缺少`-----BEGIN OPENSSH PRIVATE KEY-----`首尾标记，记事本复制丢失换行。
✅ 建议：VS Code打开私钥文件，完整复制，不要使用Windows记事本。

### 2. 服务器.ssh目录权限过高，SSH拒绝登录

```
# 必须严格权限
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

> 
> 权限大于700，SSH直接拒绝密钥登录，是服务器SSH部署高频坑。

### 3. Workflow权限不足，无法写入gh-pages分支

现象：打包成功，但是无法推送产物，报错ref更新失败。
解决：仓库Settings → Actions → General → Workflow permissions，开启Read and write permissions；yml头部配置permissions。

```
permissions:
  contents: write
  pages: write
  id-token: write
```

### 4. SSH Host key校验失败，中间人拦截报错

现象：`Host key verification failed`。
根因：服务器IP变更、重装系统导致主机指纹变化。
修复：重新执行`ssh-keyscan -H 服务器IP`更新Secrets中SSH_KNOWN_HOSTS；**不推荐直接关闭StrictHostKeyChecking**，有中间人攻击风险。

### 5. rsync --delete参数误删服务器文件

现象：部署后服务器其他目录文件丢失。
根因：rsync `--delete`会删除远端目标目录中本地不存在的文件，路径配置错误会大范围删除文件。

> 
> 测试阶段务必移除--delete，确认路径无误再启用。

## 六、快速故障定位流程（通用排查步骤，建议按顺序执行）

遇到部署异常，按下面顺序排查，减少试错时间：

1. 查看Actions日志：确认打包是否真正成功，有没有报错。
2. 下载CI打包产物，本地serve预览：

```
npx serve dist
```

> 
> 如果CI产物本地打开就404，说明是打包配置问题，不是服务器/GitHub Pages问题。

3. 访问线上页面，打开F12-Network面板，看请求路径、状态码。
4. 检查打包产物目录名称：build/dist是否匹配配置。
5. 核对base/homepage基础路径。
6. 浏览器强制刷新 Ctrl+F5，排除本地缓存。
7. 私有服务器部署：单独测试SSH密钥，本地机器手动ssh登录验证密钥可用性。

## 七、预防方案：上线前校验规范

1. 本地打包预览：每次提交前`npm run build && serve`，验证页面、路由、资源。
2. CI流水线增加前置校验：lint、type检查，不通过直接终止发布。
3. 环境区分：dev分支仅打包校验，main分支执行部署。
4. 密钥最小权限原则：服务器部署账号不使用root，部署密钥限制命令。
5. 部署通知：流水线成功/失败推送消息，快速感知异常。

## 总结

GitHub自动化部署的绝大多数故障，都不是代码逻辑Bug，而是**环境差异、路径配置、缓存、权限**四类问题。
资源404优先排查基础路径和产物目录；构建失败优先看Node版本和镜像源；页面不更新优先排查静态资源缓存；SSH部署报错优先校验密钥和服务器目录权限。
这份清单可以作为模板，后续遇到部署问题直接对照逐项排查，大幅减少排障耗时。





https://my.feishu.cn/wiki/XKcAwRcoEiWQN1kw4JjcesJv6Kb
https://my.feishu.cn/wiki/AOUVwUkECi2eMpkaeubcZ2uS6Jg
https://my.feishu.cn/wiki/AOUVwUkECi2eMpkaeubcZ2uS6Jg
https://my.feishu.cn/wiki/Ja2Aw5ubGiclSukF3j0cBGOm6Fg
https://my.feishu.cn/wiki/Xr1VwPgA9i89p4kTfNFcyNrq6gg
https://my.feishu.cn/wiki/VmqDwZQIqiOKH7kqg1FcoCE56Ge
https://my.feishu.cn/wiki/CzJ6wjoQoifcLHkRrrfcXIQn64b
https://my.feishu.cn/wiki/VNg9whkvmiQ5Aokg37icxaDl6vf
https://my.feishu.cn/wiki/WtdiwOQEIib1t5k547nckagP6Ic
https://my.feishu.cn/wiki/UDivwyO4tiyEsnkEz2ichT0Y63f
https://my.feishu.cn/wiki/SvunwztvtivWsLkDwzzcg6wf62d
https://my.feishu.cn/wiki/MiT9w44QDiyJP6kpmt3cKuUZ67b
https://my.feishu.cn/wiki/FWcdw1d6hi8xxhkXUesctfG56Xe
https://my.feishu.cn/wiki/DxxbwmHVRiCvNxkaO6XcdWq361c
https://my.feishu.cn/wiki/AJbPwCSsgibEWZkwgQwc2OWs6qh
https://my.feishu.cn/wiki/O56lw4w7MieAtikq6HdcE2EI6uh
https://my.feishu.cn/wiki/S7uVw66K6iB20vk7QlRcvnNF63d
https://my.feishu.cn/wiki/OfREwxCNYieLOYkY2ALcRORc62f
https://my.feishu.cn/wiki/H5o4w4JUSiwdRVkk5QycVt1466g
https://my.feishu.cn/wiki/W03hwW734iOmt4kU190chjIY67b
https://my.feishu.cn/wiki/C8xsw3QgViuV5tkhccGcn58a6Zc
https://my.feishu.cn/wiki/Mjr4wJKhhiJAchkfquFcJicJ61f
https://my.feishu.cn/wiki/HMj1wrj0piOUe2kfc5CcJ1UG6zb
https://my.feishu.cn/wiki/Tt5bwYB28inPVgkgJOlcs2jp6Qb
https://my.feishu.cn/wiki/ShE9w9Mz5i3rrsk3dbJc72fW6Kc
https://my.feishu.cn/wiki/Myr4wrBH6iph7jkwJMzc6poW6Dd
https://my.feishu.cn/wiki/E5e8wcbFViRI1GkqCs6cENgN6id
https://my.feishu.cn/wiki/UXhJwzmNIiGwxpkB0UGcD0Cg65c
https://my.feishu.cn/wiki/PwpVwQkqdiiOYRkgtHFcN11H6Ch
https://my.feishu.cn/wiki/Q3w9wBf5IizauFkqrj3cRFyz6zb
https://my.feishu.cn/wiki/XlDMwhcR5ivjDkkBgEWcNpS76Dx
https://my.feishu.cn/wiki/YITuwV3SfiZ40rketfnctLYg6Qb
https://my.feishu.cn/wiki/Hjy3wSzvPiDRXLkmf2Bckp5O6Hd
https://my.feishu.cn/wiki/UpE5wP338iQ4iKkKXk3cxhxZ6ic
https://my.feishu.cn/wiki/VWtDw9v2rihz61kWi1qc5JVA6Q5
https://my.feishu.cn/wiki/Yy5ZwHpdsiS1Thk1rircc6gn60k
https://my.feishu.cn/wiki/Ze1Qw2ru9iOSTLkBUFacID7J6Dd
