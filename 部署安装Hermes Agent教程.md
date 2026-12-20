# 安装Hermes Agent教程
**安装前准备：环境要求**
先确认你机器上有这些东西：
|依赖	|版本要求	|检查命令|
|:--:|:--:|:--:|
|Python	|3.11+	|python3 --version|
|Git	|任意	|git --version|
|Node.js	|22+	|node --version|
|磁盘空间	|~2GB	|含 Playwright Chromium|

**Python 版本不对？** 推荐用 pyenv 管理：
```shell
curl -fsSL https://pyenv.run | bash
pyenv install 3.11
pyenv global 3.11
```
**Node.js 没装？** 用 nvm：
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
nvm install 22
```
## git clone 超时
**GitCode 镜像（推荐）**
GitCode 是国内最稳定的 GitHub 镜像之一，速度快、无需代理：
```shell
git clone https://gitcode.com/GitHub_Trending/he/hermes-agent.git ~/.hermes/hermes-agent
```
|镜像站|	用法|
|:--:|:--:|
|GitCode（推荐）	|https://gitcode.com/GitHub_Trending/he/hermes-agent.git|
|ghfast.top	|https://ghfast.top/https://github.com/...|
|ghproxy.cn	|https://ghproxy.cn/https://github.com/...|

