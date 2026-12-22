# 安装Hermes Agent教程
**第1步：安装系统依赖**
```shell
sudo yum install -y python3 python3-pip git curl
```
**第 2 步：克隆hermes代码仓库**
```shell
git clone https://github.com/NousResearch/hermes-agent.git ~/.hermes-agent
cd ~/.hermes-agent
```
**git clone 超时**
官方安装脚本第一步就是 git clone https://github.com/NousResearch/hermes-agent.git。在国内直连 GitHub，这个操作大概率卡死。
**方案 ：GitCode 镜像（推荐）**
GitCode 是国内最稳定的 GitHub 镜像之一，速度快、无需代理：
```shell
git clone https://gitcode.com/GitHub_Trending/he/hermes-agent.git ~/.hermes/hermes-agent
cd ~/.hermes/hermes-agent
```
**GitHub 镜像站**
如果 GitCode 访问有问题，可以用这些镜像加速站：
```shell
git clone https://ghfast.top/https://github.com/NousResearch/hermes-agent.git ~/.hermes/hermes-agent
```
|镜像站	|用法|
|:--:|:--:|
|GitCode（推荐）|	https://gitcode.com/GitHub_Trending/he/hermes-agent.git|
|ghfast.top	|https://ghfast.top/https://github.com/...|
|ghproxy.cn	|https://ghproxy.cn/https://github.com/...|

**安装uv**
```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```
**uv 和 pip 依赖安装失败**
Hermes Agent 用 uv 作为包管理器（Termux 上降级为 pip）。无论哪个，核心问题是 PyPI 官方源在国内太慢。
uv 镜像配置
```shell
export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/
```
或者用清华源：
```shell
export UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple/
```
写入 ~/.bashrc 或 ~/.zshrc 持久化：
```shell
echo 'export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/' >> ~/.bashrc
source ~/.bashrc
```

**第 3 步：创建虚拟环境**
```shell
uv venv .venv
source .venv/bin/activate  #激活uv虚拟环境
uv install -r requirements.txt #同步python环境
```