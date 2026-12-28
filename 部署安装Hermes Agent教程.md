# 安装Hermes Agent教程
**第1步：安装系统依赖**
```shell
# 更新系统
sudo dnf update -y
# 安装必要工具
sudo dnf install -y curl git tar
```
国内网络镜像配置
如果 GitHub 访问较慢，先配置镜像：
```shell
# 配置 PyPI 镜像
export UV_INDEX_URL="https://mirrors.aliyun.com/pypi/simple"

# 配置 npm 镜像
export NPM_CONFIG_REGISTRY=https://registry.npmmirror.com

# 配置 Playwright 镜像
export PLAYWRIGHT_DOWNLOAD_HOST=https://npmmirror.com/mirrors/playwright
```
官方一键安装
```shell
# 执行官方安装脚本
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```
要是卡顿,克隆项目到本地
```shell
git clone https://gitcode.com/GitHub_Trending/he/hermes-agent.git
```
将下面代码复制到安装目录
```shell
mkdir -p ~/.hermes
cp -r ~/hermes-agent ~/.hermes/hermes-agent
```
进入目录并执行安装脚本
```shell
cd ~/.hermes/hermes-agent && bash scripts/install.sh
```
重载环境变量
```shell
# source ~/.bashrc
```
验证
```shell
hermes --version
```
配置模型与初始化
```shell
# 运行交互式配置向导：
hermes setup
```
选择 Quick Setup，按提示填入模型服务商（如 DeepSeek、OpenRouter）的 API Key，选择模型并确认存储路径（默认 ~/.hermes）。
直接输入 hermes 进入对话，发一句 “你好” 测试响应；首次配置失败可重新运行 hermes model 调整。
配置系统服务与防火墙
```shell
# 安装用户级网关服务并启用持久化：
hermes gateway install
sudo loginctl enable-linger $USER
hermes gateway start
```
```shell
# 查看服务状态：
hermes gateway status
journalctl --user -u hermes-gateway -f
```
```shell
# 开放防火墙端口（默认 9119）：
sudo firewall-cmd --permanent --add-port=9119/tcp
sudo firewall-cmd --reload
```
浏览器访问 http://服务器IP:9119，登录后即可使用 Web UI。公网暴露建议配 Nginx + HTTPS，并限制访问来源。

📌 部署检查
数据备份：配置和记忆存在 `~/.hermes`，重装前先备份该目录。
服务自启：`enable-linger` 确保登出后仍运行，服务器重启后自动恢复。
故障排查：用 `hermes doctor` 诊断环境，网关异常看 `journalctl` 日志。