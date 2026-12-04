---
layout: post
title: "Python itertools 的排列与组合"
description: "用 itertools 生成排列和组合，了解是否考虑顺序。"
date: 2023-03-27 16:15:00 +0800
permalink: /notes/combinations/
categories: ["Python"]
tags: ["Python"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

1. python3.8 function

```bash
math.comb(n, k) #组合
math.perm(sum_,2) #排列
```

1. from scipy.special import comb, perm

```bash
from scipy.special import comb, perm
perm(3, 2)   # 有序
6.0
comb(3, 2)  # 无序
3.0
```
