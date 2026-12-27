# 私有仓库 GitHub 部署方案：SSH 密钥安全发布到远程服务器.md
## 前言
前面文章介绍了 GitHub Pages 静态站点部署，但它有明显局限：只能托管静态页面、私有仓库Pages存在流量限制，并且无法直接部署到自己的云服务器。当项目代码存放在**私有GitHub仓库**，需要把前端/Node项目自动发布到阿里云、腾讯云、自建VPS等远程服务器时，就需要基于SSH密钥的CI/CD流水线。

私有仓库场景最大的痛点就是**安全**：不能把服务器账号密码硬编码到代码；不能复用个人SSH私钥；一旦凭证泄露，服务器会面临被入侵风险。本文基于GitHub Actions，采用独立部署专用SSH密钥，实现代码Push触发自动打包，通过rsync把产物上传到服务器，同时执行远程部署脚本，全程不暴露服务器凭证。

> 适用场景
> 1. GitHub私有仓库，Vue/React/Node静态项目，部署到自有Linux服务器
> 2. 不希望使用GitHub Pages，需要部署到独立域名服务器
> 3. 需要CI自动打包、上传文件、执行服务重启（Nginx重载、Node服务重启）
>
> 前置条件
> 1. 私有GitHub仓库，本地代码可正常打包，输出dist目录
> 2. 一台Linux远程服务器，开放SSH端口（默认22，自定义端口自行调整）
> 3. 服务器新建独立部署用户，不直接使用root账号进行发布
> 4. 本地安装git，可正常提交代码到私有仓库

## 一、整体架构与两种部署思路
### 方案A：Actions主动推送文件（本文使用）
GitHub Actions云虚拟机拉取私有仓库源码 → 安装依赖打包 → 通过SSH+rsync将dist目录上传到服务器 → 在服务器执行部署脚本（备份旧文件、重载Nginx）
> 优点：打包环境统一；打包在CI完成，服务器只负责存放静态资源，服务器不需要安装Node环境。适合前端静态项目。

### 方案B：服务器主动拉取代码
CI触发后，服务器通过deploy key拉取私有仓库代码，在服务器本地打包。
> 优点：CI不持有服务器SSH私钥，安全性更高；缺点是服务器需要长期维护Node环境，适合后端项目。

本文重点讲解**方案A**，也是前端项目最常用的SSH自动部署方案。

## 二、服务器准备：创建独立部署用户
安全第一原则：**禁止直接使用root账号做CI部署**，一旦密钥泄露，攻击者拿到服务器最高权限。
1. 登录服务器，新建部署用户`deploy`
```bash
sudo useradd -m deploy
# 设置密码（可选）
sudo passwd deploy
# 创建网站目录，赋予deploy用户读写权限
sudo mkdir -p /data/www/site
sudo chown -R deploy:deploy /data/www/site
```
2. 切换到deploy用户，生成ssh目录
```bash
su deploy
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```
> .ssh目录权限必须严格700，authorized_keys必须600；权限过大会导致SSH拒绝登录，是高频踩坑点。

## 三、生成独立部署SSH密钥对
> 重点：**单独生成一套密钥，专门用于GitHub Actions部署，不要复用你本地电脑登录服务器的私钥**。密钥不带密码，因为CI流水线是无人值守自动运行，无法手动输入密钥密码。
本地电脑执行：
```bash
ssh-keygen -t ed25519 -f gh-deploy-key -N "" -C "github-actions-private-repo-deploy"
```
执行完成后，当前目录生成两个文件
- `gh-deploy-key`：私钥（敏感！只放到GitHub仓库Secrets，绝不提交到代码仓库）
- `gh-deploy-key.pub`：公钥，放到服务器deploy用户的authorized_keys

将公钥写入服务器deploy用户授权列表：
```bash
# 将公钥内容追加到服务器deploy的authorized_keys
cat gh-deploy-key.pub | ssh deploy@服务器IP "cat >> ~/.ssh/authorized_keys"
```

### 安全加固（可选推荐）
可以限制这个部署密钥仅能执行部署脚本，禁止交互式shell登录。
修改`authorized_keys`，在公钥前面增加限制配置：
```
restrict,command="/data/deploy-script.sh" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIB...
```
这个配置的作用：使用该密钥连接服务器时，**只能执行指定脚本，不能打开交互式终端**，就算私钥泄露，攻击者也无法登录服务器操作其他文件。

## 四、获取服务器HostKey（防中间人攻击）
很多教程直接关闭StrictHostKeyChecking，会引入中间人攻击风险。推荐把服务器hostkey存入GitHub Secrets，做主机校验。
本地执行命令获取服务器hostkey：
```bash
ssh-keyscan -H 你的服务器IP
```
复制输出结果，保存，后面存入GitHub Secrets的`SSH_KNOWN_HOSTS`。

## 五、私有仓库配置Secrets（核心）
进入私有仓库 → Settings → Secrets and variables → Actions，新建4个Secret：
1. `SSH_PRIVATE_KEY`：完整私钥内容，包含`-----BEGIN OPENSSH PRIVATE KEY-----`和结尾`-----END OPENSSH PRIVATE KEY-----`，**完整复制，不要丢换行**
2. `SSH_HOST`：服务器IP或者域名
3. `SSH_USER`：服务器部署用户名，本例为`deploy`
4. `SSH_KNOWN_HOSTS`：上一步ssh-keyscan拿到的主机密钥

> 重要提醒：私有仓库Secrets仅在本仓库生效，PR来自fork仓库不会带入Secrets，防止泄露。

## 六、编写GitHub Actions工作流 .github/workflows/ssh-deploy.yml
```yaml
name: 私有仓库SSH自动部署到远程服务器
on:
  push:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # 1.拉取私有仓库源码，私有仓库无需额外token，内置GITHUB_TOKEN
      - name: Checkout 源码
        uses: actions/checkout@v4

      # 2.配置Node环境，打包前端项目
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      # 3.安装依赖，使用国内镜像加速
      - name: Install dependencies
        run: npm install --registry=shturl.cc/r3ZM3w5H0uuJyzczCs35

      # 4.打包生成dist静态资源
      - name: Build project
        run: npm run build

      # 5.使用ssh-deploy Action，rsync上传dist目录至服务器
      - name: Rsync部署静态文件到服务器
        uses: easingthemes/ssh-deploy@v5.0.3
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          REMOTE_HOST: ${{ secrets.SSH_HOST }}
          REMOTE_USER: ${{ secrets.SSH_USER }}
          # 自定义SSH端口，默认22，非默认端口修改这里
          REMOTE_PORT: "22"
          # 本地需要上传目录
          SOURCE: "./dist/"
          # 服务器目标目录
          TARGET: "/data/www/site"
          # rsync参数：保留权限，删除远端多余旧文件，排除不需要目录
          ARGS: "-avzr --delete --exclude .git"
          # 服务器主机密钥，防止中间人攻击
          SSH_KNOWN_HOSTS: ${{ secrets.SSH_KNOWN_HOSTS }}

      # 6.远程执行脚本，重载Nginx、备份等操作
      - name: 远程执行部署后置脚本
        uses: appleboy/ssh-action@v1.2.5
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            echo "部署完成，重载nginx"
            sudo nginx -t
            sudo systemctl reload nginx
```

### 配置说明
1. `actions/checkout@v4`：私有仓库拉取代码不需要额外配置，内置`GITHUB_TOKEN`默认拥有私有仓库读权限
2. easingthemes/ssh-deploy：基于rsync增量上传，只上传变更文件，速度快；`--delete`参数会删除远端目标目录中本地不存在的文件，适合静态站点。
> ⚠️ `--delete`谨慎使用，如果路径配置错误，可能误删服务器文件。测试阶段建议去掉`--delete`。
3. appleboy/ssh-action：SSH远程执行命令，部署完成后执行Nginx重载、日志清理等操作。

## 七、提交代码，触发流水线
```bash
git add .github/workflows/ssh-deploy.yml
git commit -m "feat: 新增SSH自动部署流水线，发布到VPS"
git push origin main
```
推送后，进入仓库Actions页面查看任务日志。绿色成功，红色查看日志定位错误。

## 八、服务器Nginx简单配置示例
网站目录`/data/www/site`，Nginx配置参考：
```nginx
server {
    listen 80;
    server_name shturl.cc/uaBZ;
    root /data/www/site;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```
配置完成后执行`nginx -t`校验配置，`systemctl reload nginx`生效。

## 九、安全规范（私有仓库必须重视）
1. **密钥隔离**：部署专用密钥只给deploy用户，禁止root登录，密钥泄露影响范围可控。
2. **最小权限**：deploy用户仅拥有网站目录读写权限，不赋予全局sudo；如需sudo，只开放nginx重载这类指定命令。
3. **密钥轮换**：一旦密钥疑似泄露，直接删除服务器authorized_keys里面对应的公钥，重新生成密钥对，更新GitHub Secrets即可。
4. **不要关闭主机校验**：不要写`StrictHostKeyChecking=no`，存在中间人攻击风险。
5. 流水线日志会自动mask Secrets，私钥不会明文输出到日志。

## 十、高频踩坑排查
### 坑1：Permission denied (publickey)
1. 私钥复制不全，缺少首尾标记，换行丢失（Windows记事本粘贴很容易损坏私钥，推荐VS Code复制）
2. 服务器`~/.ssh`目录权限700，authorized_keys权限600，权限过大SSH拒绝登录
3. 公钥没有正确写入deploy用户的authorized_keys，或者写到root用户文件
4. 服务器防火墙/安全组拦截SSH端口

### 坑2：Host key verification failed
服务器IP变更，或者SSH主机密钥更新，重新执行ssh-keyscan，更新Secrets中的SSH_KNOWN_HOSTS。

### 坑3：rsync上传后文件丢失
rsync参数`--delete`会删除远端多余文件，测试阶段先移除；检查TARGET目录路径是否正确。

### 坑4：私有仓库Checkout失败
私有仓库默认GITHUB_TOKEN只读，一般不会失败；如果是组织私有仓库，检查仓库Action权限。

### 坑5：远程执行sudo命令提示无权限
deploy用户默认不能sudo。修改sudoers文件，允许deploy免密执行nginx重载，不要开启全部sudo权限。
```bash
sudo visudo
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl reload nginx, /usr/sbin/nginx -t
```

### 坑6：CI打包正常，上传后页面空白，资源404
Vite项目检查base路径，部署到服务器根域名，base设置为`./`。

## 十一、扩展优化
1. **多环境部署**：dev分支部署测试服务器，main分支部署生产服务器，在secrets区分两套服务器信息，工作流通过分支判断选择目标主机。
2. **部署备份**：每次发布前，在远程脚本对网站目录打包备份，发布失败一键回滚。
3. **部署通知**：部署成功/失败推送钉钉、企业微信消息。
4. **限流与安全防护**：服务器开启fail2ban，拦截SSH暴力破解，关闭密码登录，仅允许密钥登录SSH。
5. **制品缓存**：CI打包产物缓存，减少重复打包耗时。

## 总结
私有仓库搭配GitHub Actions + SSH密钥部署，相比GitHub Pages，自由度更高，可以直接发布到自己的云服务器。整套方案的核心不在于yml配置，而在于**SSH密钥最小权限安全模型**：独立部署用户、专用密钥、限制密钥可执行命令、主机密钥校验，避免一旦凭证泄露导致服务器被完全接管。

整个流程：代码Push → CI自动打包 → rsync增量上传静态资源 → 远程执行脚本更新站点。后续开发只需要提交代码，流水线自动完成发布，适合私有业务项目、内部管理后台、企业文档站点。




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
