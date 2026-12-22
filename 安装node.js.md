# 安装node.js
## npm镜像配置方案
永久修改镜像源
```shell
npm config set registry https://registry.npmmirror.com
```
验证配置：
```shell
npm config get registry
```
返回 https://registry.npmmirror.com 即表示成功

npm国内下载镜像汇总：
npm官方原始镜像: https://registry.npmjs.org/
淘宝npm镜像：http://registry.npmmirror.com
阿里云npm镜像: https://npm.aliyun.com
腾讯云npm镜像: https://mirrors.cloud.tencent.com/npm/
华为云npm镜像: https://mirrors.huaweicloud.com/repository/npm/
网易npm镜像: https://mirrors.163.com/npm/
中科大开源镜像站: http://mirrors.ustc.edu.cn/
清华大学开源镜像站: https://mirrors.tuna.tsinghua.edu.cn/

配置
```shell
# CentOS/RHEL 系统
curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -
sudo yum install -y nodejs
```