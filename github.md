# github
##  初始设置
- **设置姓名和邮箱地址**
首先来设置使用Git时的姓名和邮箱地址。名字请用英文输入。
```bash
$ git config --global user.name "Firstname Lastname" 
$ git config --global user.email "your_email@example.com"
```
这个命令，会在“～/.gitconfig”中以如下形式输出设置文件。
```JS
[user] 
  name = Firstname Lastname 
  email = your_email@example.com
```
- **设置SSH Key**
```Shell
$ ssh-keygen -t rsa -C "your_email@example.com" Generating public/private rsa key pair. 
Enter file in which to save the key (/Users/your_user_directory/.ssh/id_rsa): 按回车键 
Enter passphrase (empty for no passphrase): 输入密码 
Enter same passphrase again: 再次输入密码
```
输入密码后会出现以下结果。
```shell
Your identification has been saved in /Users/your_user_directory/.ssh/id_rsa. 
Your public key has been saved in /Users/your_user_directory/.ssh/id_rsa.pub. 
The key fingerprint is: 
fingerprint值 your_email@example.com 
The key's randomart image is: 
+--[ RSA 2048]----+ 
| .+ + | 
| = o O . | 
略
```
可以用手中的私人密钥与GitHub进行认证和通信了。让我们来实际试一试。
```bash
$ ssh -T git@github.com The authenticity of host 'github.com (207.97.227.239)' can't be established. 
RSA key fingerprint is fingerprint值 ． 
Are you sure you want to continue connecting (yes/no)？ 输入yes
```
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
