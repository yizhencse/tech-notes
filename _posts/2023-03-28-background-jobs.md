---
layout: post
title: "后台执行任务"
date: 2023-03-28 16:27:00 +0800
permalink: /notes/background-jobs/
categories: ["Linux 与环境"]
tags: ["Linux 与环境"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

后台：nohup cmd &

已经开始的任务：

ctrl+z

jobs

bg 编号

disown -h %[job-spec]

其中[job-spec]是作业编号就可以离线运行

R就是正在运行S是stop

disown -h %3

nohup ./start.sh &    默认输出到nohup.out文件

nohup ./start.sh >output 2>&1 &  指定输出到output文件
