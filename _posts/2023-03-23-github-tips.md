---
layout: post
title: "Git 与 GitHub 常用操作"
description: "从提交、远程仓库到分支合并，整理日常开发常用的 Git 命令。"
date: 2023-03-23 15:05:00 +0800
permalink: /notes/github-tips/
categories: ["开发工具"]
tags: ["GitHub"]
---

遇到fatal： Connection timed out

UNSET PROXY / 重置代理

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

[常用 Git 命令清单 - 阮一峰的网络日志](http://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)

```
# 使用一次新的commit，替代上一次提交
# 如果代码没有任何新变化，则用来改写上一次commit的提交信息
$ git commit --amend -m [message]
```

```bash
git init
git add *
git status
git commit -m "message"
git branch -M main
git remote add origin https://github.com/example-user/example-ipv6.git
git remote add origin https://github.com/example-user/example-ip-alias.git
git push -u origin main
```

不想git上去的文件

放在`.gitignore` 文件中

```
# 下载远程仓库的所有变动
$ git fetch [remote]

# 显示所有远程仓库
$ git remote -v

# 显示某个远程仓库的信息
$ git remote show [remote]

# 增加一个新的远程仓库，并命名
$ git remote add [shortname] [url]

# 取回远程仓库的变化，并与本地分支合并
$ git pull [remote] [branch]

# 上传本地指定分支到远程仓库
$ git push [remote] [branch]

# 强行推送当前分支到远程仓库，即使有冲突
$ git push [remote] --force

# 推送所有分支到远程仓库
$ git push [remote] --all
```

目前的代码流程：

```bash
git add *
git status
git commit -m "message"
git config --global --unset http.proxy
git config --global --unset https.proxy
git push origin main
```

如果需要同步的话：

```bash
git pull origin main
```

Get started by [creating a new file](https://github.com/example-user/example-project/new/main) or [uploading an existing file](https://github.com/example-user/example-project/upload). We recommend every repository include a [README](https://github.com/example-user/example-project/new/main?readme=1), [LICENSE](https://github.com/example-user/example-project/new/main?filename=LICENSE.md), and [.gitignore](https://github.com/example-user/example-project/new/main?filename=.gitignore).

### …or create a new repository on the command line

```
echo "# example-project" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/example-user/example-project.git
git push -u origin main
```

### …or push an existing repository from the command line

```
git remote add origin https://github.com/example-user/example-project.gitgit branch -M main
git push -u origin main
```

### …or import code from another repository

You can initialize this repository with code from a Subversion, Mercurial, or TFS project.

[Import code](https://github.com/example-user/example-project/import)
