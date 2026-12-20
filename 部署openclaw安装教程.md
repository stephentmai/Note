# 部署openclaw安装教程

## 安装依赖包
```shell
sudo yum -y install tar vim git make cmake gcc gcc-c++
```
## 安装nvm、node.js工具
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
source .bashrc
nvm install 24
npm -v
node -v
```
## 配置npm国内镜像源
```shell
npm config set registry https://registry.npmmirror.com
```
## 给npm指定git路径
```shell
npm config set git $(which git)
```
## 改用git全局配置
```shell
git config --global url."https://github.com/".insteadof "git@github.com:"
```
## 安装最新版openclaw
```shell
npm install -g openclaw@latest --verbose
openclaw -v
```
## 初始化引导
```shell
openclaw onboard --install-daemon
```
![](img/2026-03-24-22-02-54.png)
![](img/2026-03-24-22-03-04.png)
![](img/2026-03-24-22-03-12.png)
![](img/2026-03-24-22-03-25.png)
![](img/2026-03-24-22-03-35.png)

## 查看控制台ui及访问方式
```shell
openclaw dashboard
```
打开cmd本地终端，输入命令
```bash
ssh -N -L 18789:127.0.0.1:18789 root@192.168.1.19
```


## 局域网访问openclaw配置指南
第一步允许局域网访问
```shell
openclaw config set gateway.bind lan
```
>将网关从 loopback（仅本地）模式切换为 lan（局域网/公网可访问）模式
第二部允许非安全认证（解决origin限制的关键）
```shell
openclaw config set gateway.controlUI.allowInsecureAuth true
```
第三步配置允许的来源Origins（解决跨域访问）
```shell
openclaw config set 'gateway.controlui.allowedOrigins' '["http://192.168.1.22:18789"]'
```
第四步重启网关使配置生效
```shell
openclaw gateway restart
```
第五步验证服务监听状态
```shell
openclaw gateway status
```
第六步从局域网其他设备访问
```
http://192.168.1.19:18789
```
第七步配置令牌
首次访问可能需要输入gateway token
获取token
```shell
cat ~/.openclaw/openclaw.json | grep -o '"token":"[^"]*"' | cut -d'"' -f4
```
将获取的 Token 输入浏览器页面中的「网关令牌」字段即可

## 安装微信龙虾插件
手动安装插件
```shell
openclaw plugins install "@tencent-weixin/openclaw-weixin"
```
启动插件
```shell
openclaw config set plugins.entries.openclaw-weixin.enabled true
```
扫码登陆微信
移动与无线
```shell
openclaw channels login --channel openclaw-weixin
```
终端会显示二维码，用手机微信扫码并确认授权；
重启网关
```shell
openclaw gateway restart
```
