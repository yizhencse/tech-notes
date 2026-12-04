---
layout: post
title: "VS Code Remote SSH 如何配置公钥登录"
description: "把本机公钥加入服务器，并通过 SSH 配置简化 VS Code 远程连接。"
date: 2023-03-24 18:13:00 +0800
permalink: /notes/vscode-ssh/
categories: ["开发工具"]
tags: ["Vscode"]
---

# vscode远程服务器免密：

[配置vscode 远程开发+ 免密登录](https://zhuanlan.zhihu.com/p/222452460)

1. 本机安装ssh，check ssh是否安装成功： ssh 或者 ssh-V

2. vscode安装remote development 插件

3. 配置密钥

- （1）在本地机器生成密钥对(公钥+私钥)：ssh-keygen
- （2）私钥放本机，公钥放远程(~/.ssh路径下)
- （3）在远程机器用公钥生成authorized_keys：
    - 进入home目录下的.ssh文件夹：cd ~/.ssh
    - cat id_rsa.pub >> authorized_keys
- （4）vscode config文件加入本机私钥路径

<aside>
⛳ 建议直接cat 本地的id_rsa.pub，然后复制内容到服务器的~/.ssh/authorized_keys中新增一行

#生成密钥对

ssh-keygen

# 客户端

cat ~/.ssh/id_rsa.pub (linux)

type C:\Users\用户名\.ssh\id_rsa.pub（windows）

# 服务端

vim ~/.ssh/authorized_keys

</aside>

# 跑代码需要频繁输入sudo的密码

[免密码使用sudo和su](https://www.jianshu.com/p/5d02428f313d)

sudo免密：

`vi /etc/sudoers`

`your_user_name ALL`=(ALL) NOPASSWD: ALL
