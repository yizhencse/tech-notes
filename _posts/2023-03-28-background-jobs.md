---
layout: post
title: "Linux 如何让任务在退出终端后继续运行"
description: "用 nohup 启动新任务，或用 bg 和 disown 处理已经运行的任务。"
date: 2023-03-28 16:27:00 +0800
permalink: /notes/background-jobs/
categories: ["Linux 与环境"]
tags: ["Linux 与环境"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

如果任务还未启动，可以用 `nohup` 启动，并指定日志文件：

```bash
nohup ./start.sh > output.log 2>&1 &
```

这条命令把标准输出和错误输出写进同一个文件。稍后可以用 `tail -f output.log` 看进度。

如果任务已经在 Bash 前台运行，可以按 `Ctrl+Z` 暂停，再用下面的命令恢复到后台：

```bash
jobs
bg %3
disown -h %3
```

这里的 `3` 是 `jobs` 显示的作业编号。退出终端前，确认任务有自己的日志输出，必要时用新开的会话检查进程是否仍然运行。
