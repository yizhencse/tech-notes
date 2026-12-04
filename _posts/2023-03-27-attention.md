---
layout: post
title: "Attention"
date: 2023-03-27 16:15:00 +0800
permalink: /notes/attention/
categories: ["Python"]
tags: ["Python"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

## Python判断对象是否相等（== 和 is）

Python中的对象包含三个基本要素，分别是：

> id：用来唯一标识一个对象，可以理解为内存地址；
type：标识对象的类型；
value：对象的值；
>

== ：比较两个对象的内容是否相等，即两个对象的 value 是否相等，无论 id 是否相等，默认会调用对象的 **eq**()方法

is： 比较的是两个对象是不是完全相同，即他们的 id 要相等。

```
     也就是说如果  a is b  为 True，那么 a == b 也为True
```
