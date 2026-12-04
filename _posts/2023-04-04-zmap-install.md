---
layout: post
title: "ZMAP"
date: 2023-04-04 16:12:00 +0800
permalink: /notes/zmap-install/
categories: ["网络与服务器"]
tags: ["网络与服务器"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

## zmapv6 installation (ask in IPv4 network)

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
