# GitHub Pages 完整部署指南：绑定自定义域名与 HTTPS 配置踩坑.md
## 前言
GitHub Pages 凭借免费托管、和仓库深度集成、搭配 GitHub Actions 自动部署的优势，成为很多开发者搭建个人博客、技术文档、项目演示页的首选。默认域名格式为 `用户名.github.io/仓库名`，虽然开箱即用，但存在两个明显短板：域名过长、品牌感弱。

将 GitHub Pages 绑定自己的独立域名，再开启 HTTPS，网站地址就可以变成 `shturl.cc/fw`，不仅简洁专业，还能满足搜索引擎收录、浏览器安全标识的要求。但自定义域名配置涉及 GitHub 仓库设置、域名解析、证书签发，**坑非常多**：解析不生效、HTTPS 勾选置灰、部署后 CNAME 丢失、CDN 缓存导致页面访问异常。

本文完整覆盖从域名准备、解析配置、仓库设置、CNAME 文件编写、HTTPS 证书签发，到大量实战踩坑排查，适用于手动部署或 GitHub Actions 自动部署场景。

> 前置条件
1. 已经拥有一个可正常管理的域名（在阿里云、腾讯云、Cloudflare 等服务商购买）
2. GitHub Pages 站点已经可以通过默认 `xxx.github.io` 域名正常访问
3. 域名服务商支持修改 DNS 解析记录
4. 如果使用 GitHub Actions 自动部署，要注意 CNAME 文件会被打包到静态产物中

## 一、两种域名类型说明
绑定自定义域名分为两种场景，很多人混淆这两种记录类型，直接导致配置失败：
1. **子域名（推荐，例如 shturl.cc/Hpu2TpX1C）**
    使用 CNAME 记录，指向 `用户名.github.io`，配置简单，HTTPS 证书更容易签发，绝大多数个人站点都用这种。
2. **根域名（裸域名 shturl.cc/UxFR，不带www）**
    不能使用CNAME，只能用 A 记录指向 GitHub Pages 的服务器IP列表。缺点：IP 有可能变更，后续需要维护。
> 官方更推荐优先使用**子域名**。

## 二、仓库内配置 CNAME 文件（重中之重，自动部署必看）
CNAME 文件作用：告诉 GitHub Pages 当前站点绑定的自定义域名。
> ⚠️ 最大坑：**使用 GitHub Actions 自动部署时，如果只在 GitHub 网页后台填写域名，不把 CNAME 放进项目打包产物，下次流水线部署会直接覆盖、丢失域名配置，网站恢复成默认 github.io 地址！**

操作步骤：
1. 在项目**源码根目录**新建 `CNAME` 文件（无后缀，不是 CNAME.txt）
2. 文件里面**只写一行域名，不要加 https、不要加斜杠，末尾不要多余换行**
示例内容：
```
shturl.cc/Hpu2TpX1C
```
3. 把这个文件打包进 `dist` 输出目录。
    - Vite / Vue / React：放在 `public` 文件夹下，打包会自动复制到dist根目录
    - Hugo / Hexo：放到站点源文件静态目录
4. 提交源码，推送到仓库，触发 GitHub Actions 重新打包部署。

> 不要在gh-pages分支手动新建CNAME，一旦流水线重新部署，该分支文件会被覆盖。

## 三、域名服务商配置解析记录
### 场景1：子域名 shturl.cc/Hpu2TpX1C（CNAME）
进入域名DNS解析后台，添加一条解析：
- 记录类型：`CNAME`
- 主机记录：`blog`
- 记录值：`你的用户名.github.io`
- TTL：5分钟或者默认即可

> 等待解析生效：DNS解析存在全球缓存，一般几分钟到24小时。可以用 nslookup / ping 命令验证解析是否生效。
```bash
# Windows / Mac / Linux 验证解析
nslookup shturl.cc/Hpu2TpX1C
```

### 场景2：根域名 shturl.cc/UxFR（A记录）
添加多条A记录，指向GitHub Pages官方IP：
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
> 注意：GitHub 会不定期调整IP，根域名方式后续如果突然无法访问，需要核对官方最新IP列表。
> 根域名搭配 www 子域名，建议额外配置 www 的CNAME记录，同时做域名跳转。

## 四、GitHub 仓库 Pages 后台配置
1. 打开仓库 `Settings` → `Pages`
2. 在 Custom domain（自定义域名）输入框，填入你的域名 `shturl.cc/Hpu2TpX1C`，点击保存
3. GitHub 会自动校验域名所有权
    - 校验成功：提示 `DNS check successful`
    - 校验失败：提示DNS未找到，需要回去检查解析记录，等待DNS缓存刷新

> 常见现象：解析已经配置，但GitHub校验失败。大多是DNS全球节点还没同步，等待一段时间重试。

## 五、开启 HTTPS（踩坑最多的环节）
在 Custom domain 下方有选项：**Enforce HTTPS（强制HTTPS）**
✅ 勾选后：所有 HTTP 访问会自动301跳转到 HTTPS，浏览器地址栏出现安全小锁。

### 高频问题：Enforce HTTPS 选项灰色无法勾选
原因：GitHub 需要为你的域名签发 Let’s Encrypt 免费SSL证书，签发失败则按钮置灰。
触发置灰的常见原因：
1. DNS解析还没有全球生效，域名校验失败
2. 域名有CDN、防火墙拦截（例如国内DNS、安全防护）
3. 域名之前绑定过其他GitHub仓库，存在证书冲突
4. 根域名A记录配置不全，缺少部分IP
5. 域名被风控、域名未完成实名认证（国内域名）

解决办法：
1. 等待 10~30分钟，让DNS解析同步完成，重新刷新页面
2. 确认域名解析无误，删除旧的冲突解析记录
3. 把自定义域名输入框清空，保存，重新填写域名，触发重新申请证书
4. 关闭域名服务商的DDoS防护、CDN代理，等证书签发成功后再开启

> 证书签发成功后，Enforce HTTPS 就可以勾选。勾选完成后，建议等待几分钟，让全站HTTPS规则生效。

## 六、验证站点访问
访问 `https://shturl.cc/Hpu2TpX1C`
检查：
1. 直接访问HTTP地址，自动跳转到HTTPS
2. 页面正常打开，静态资源（js/css/img）全部HTTPS加载，无混合内容报错
3. 打开浏览器开发者工具Console面板，确认没有混合资源警告

> 混合内容坑：页面HTML是HTTPS，但css、图片写死http地址，浏览器会拦截资源，页面样式错乱。需要统一改成相对路径或者https链接。

## 七、实战踩坑合集（重点）
### 坑1：Actions自动部署后自定义域名失效
现象：配置好域名，一次流水线部署之后，网站变回 `xxx.github.io`
根因：dist目录缺少CNAME文件，部署覆盖gh-pages分支，CNAME丢失。
✅ 解决方案：将CNAME放到public目录，保证打包后dist根目录存在CNAME。

### 坑2：域名解析正常，但GitHub DNS校验失败
DNS本地ping正常，但GitHub服务器全球节点访问不到。国内域名服务商DNS缓存延迟很常见。
✅ 方案：等待一段时间；或者改用Cloudflare DNS加速解析。

### 坑3：HTTPS证书反复失效
1. 域名过期、域名实名认证失效
2. 域名解析记录被误删
3. GitHub Pages IP变更（根域名A记录模式）

### 坑4：访问自定义域名出现404页面
- 检查gh-pages分支是否正常部署成功
- 检查CNAME文件名，不能是 CNAME.txt，Windows系统容易自动加后缀
- 检查打包后的dist目录是否存在index.html

### 坑5：CDN代理后，HTTPS跳转异常
如果使用Cloudflare做CDN：
- SSL模式建议设置为 `Full` 或者 `Full(strict)`
- 不要使用Flexible模式，会出现证书不匹配问题

### 坑6：多仓库共用同一个域名
一个自定义域名**只能绑定一个GitHub Pages仓库**，重复绑定会直接导致证书签发失败，DNS校验报错。

### 坑7：网站资源路径错误，页面空白
使用自定义域名后，vite.config.js中base建议改为 `./`
```js
export default defineConfig({
  base: './'
})
```
> 对比默认github.io二级路径：二级路径需要配置`/仓库名/`；自定义独立域名不需要子路径。

## 八、额外优化：域名重定向（www 和裸域名互跳）
很多场景下希望 `shturl.cc/UxFR` 自动跳转到 `shturl.cc/3nqgs26B`，或者反过来。
GitHub Pages原生不支持配置301跳转，推荐两种方案：
1. 域名DNS服务商提供的域名转发功能（简单）
2. 在Cloudflare后台配置页面规则，设置301永久重定向

## 九、总结
GitHub Pages绑定自定义域名+HTTPS的核心流程：准备域名 → 编写CNAME文件并打入打包产物 → 添加DNS解析记录 → GitHub后台绑定域名 → 等待证书签发 → 开启强制HTTPS。
整个流程看起来简单，但**DNS缓存、CNAME丢失、SSL证书置灰、混合资源**是高频翻车点。
手动部署项目和GitHub Actions自动部署最大区别就是CNAME文件的管理，自动部署项目一定要保证CNAME文件每次都进入dist产物，否则每次构建都会冲掉自定义域名配置。

> 提示：国内访问GitHub Pages速度不稳定，如果面向国内大量用户，可搭配Cloudflare CDN加速，同时注意国内域名备案相关规则：GitHub Pages本身服务器在海外，不要求备案，但如果接入国内CDN则需要备案。







https://content.mtime.com/review/246310918
https://content.mtime.com/review/246313438
https://content.mtime.com/review/246314054
https://content.mtime.com/review/246314743
https://content.mtime.com/review/246315502
https://content.mtime.com/review/246317049
https://content.mtime.com/review/246317497
https://content.mtime.com/review/246318053
https://content.mtime.com/review/246318564
https://content.mtime.com/review/246319027
https://content.mtime.com/review/246319555
https://content.mtime.com/review/246320494
https://content.mtime.com/review/246321028
https://content.mtime.com/review/246321547
https://content.mtime.com/review/246321893
https://content.mtime.com/review/246322506
https://content.mtime.com/review/246322939
https://content.mtime.com/review/246323297
https://content.mtime.com/review/246323902
https://content.mtime.com/review/246324275
https://content.mtime.com/review/246324807
https://content.mtime.com/review/246324807
https://content.mtime.com/review/246325826
https://content.mtime.com/review/246326268
https://content.mtime.com/review/246326695
https://content.mtime.com/review/246327301
https://content.mtime.com/review/246327750
https://content.mtime.com/review/246328302
https://content.mtime.com/review/246328678
https://content.mtime.com/review/246329314
https://content.mtime.com/review/246329739
https://content.mtime.com/review/246330218
https://content.mtime.com/review/246330664
https://content.mtime.com/review/246331210
https://content.mtime.com/review/246331634
https://content.mtime.com/review/246332091
https://content.mtime.com/review/246332579
https://content.mtime.com/review/246333043
https://content.mtime.com/review/246333578
https://content.mtime.com/review/246334952
https://content.mtime.com/review/246335304
https://content.mtime.com/review/246335829
https://content.mtime.com/review/246335561
https://content.mtime.com/review/246336828
https://content.mtime.com/review/246337605
https://content.mtime.com/review/246338170
https://content.mtime.com/review/246338521
https://content.mtime.com/review/246338768
https://content.mtime.com/review/246348526
https://content.mtime.com/review/246349464
https://content.mtime.com/review/246349000
https://content.mtime.com/review/246348795
https://content.mtime.com/review/246348339
https://content.mtime.com/review/246347692
https://content.mtime.com/review/246347610
https://content.mtime.com/review/246347334
https://content.mtime.com/review/246346805
https://content.mtime.com/review/246346417
https://content.mtime.com/review/246351197
https://content.mtime.com/review/246344381
https://content.mtime.com/review/246337605
https://content.mtime.com/review/246700814
https://content.mtime.com/review/246700558
https://content.mtime.com/review/246698693
https://content.mtime.com/review/246700042
https://content.mtime.com/review/246698605
https://content.mtime.com/review/246534009
