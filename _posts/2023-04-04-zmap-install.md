---
layout: post
title: "ZMap IPv6 分支的历史构建笔记"
description: "归档早期 ZMap IPv6 分支的依赖和源码构建命令。"
date: 2023-04-04 16:12:00 +0800
permalink: /notes/zmap-install/
categories: ["网络与服务器"]
tags: ["网络与服务器"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

## 源码构建

以下命令来自旧笔记，适用于当时使用的 IPv6 分支。依赖包名称可能随系统版本变化。

### Building from Source

```
git clone https://github.com/tumi8/zmap.git
cd zmap
```

### Installing ZMap Dependencies

On Debian-based systems (including Ubuntu):

```
sudo apt-get install build-essential cmake libgmp3-dev gengetopt libpcap-dev flex byacc libjson-c-dev pkg-config libunistring-dev
```

On RHEL- and Fedora-based systems (including CentOS):

```
sudo yum install cmake gmp-devel gengetopt libpcap-devel flex byacc json-c-devel libunistring-devel
```

On macOS systems (using Homebrew):

```
brew install pkg-config cmake gmp gengetopt json-c byacc libdnet libunistring
```

### Building and Installing ZMap

```
cmake .
make -j4
sudo make install
```
