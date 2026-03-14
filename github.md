# github
## 连接失败
配置 Git 使用代理（适用于 VPN 环境）

打开终端或命令行工具。

设置 HTTP 和 HTTPS 代理：
```shell
git config --global http.proxy http://127.0.0.1:端口号
git config --global https.proxy http://127.0.0.1:端口号
```
验证代理设置是否生效：
```shell
git config --global -l
```
