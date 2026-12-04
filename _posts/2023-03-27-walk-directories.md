---
layout: post
title: "Python 如何遍历多级目录"
description: "用 os.walk 遍历目录树，并按文件名或扩展名筛选。"
date: 2023-03-27 16:15:00 +0800
permalink: /notes/walk-directories/
categories: ["Python"]
tags: ["Python"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

```bash
for root, ds, fs in os.walk(base):
```

首先，os.walk(base) 返回一个可迭代的对象，所以能用for循环遍历，每次得到的是一个元组（tuple），这个tuple包含三个元素：第一个是root，表示“走”到了哪个文件夹位置，第二个是在这个位置里面能看到哪些文件夹（是个列表），第三个是在这个位置里面能看到哪些文件（也是列表）。

其实这个是很直觉的：当打开任意一个文件夹（root）的时候，里面能看到的东西无非就两类：文件夹（ds）和文件（fs）。所以，我们用 os.path.join(root, f) 就能得到完整的文件地址，ds这个变量，这里是不需要用到的，除非你对搜索文件夹名称感兴趣。

```bash
import os

def findAllFile(base):
    for root, ds, fs in os.walk(base):
        for f in fs:
            fullname = os.path.join(root, f)
            yield fullname

def main():
    base = './base/'
    for i in findAllFile(base):
        print(i)

if __name__ == '__main__':
    main()
```

比如，我想找出所有的 Excel 文件（后缀名 .xls）：

```bash
def findAllFile(base):
    for root, ds, fs in os.walk(base):
        for f in fs:
            if f.endswith('.xls'):
                fullname = os.path.join(root, f)
                yield fullname
```

比如，有一个需求，需要找出 base/ 文件夹下所有文件名中包含数字的文件：

```bash
def findAllFile(base):
    for root, ds, fs in os.walk(base):
        for f in fs:
            if re.match(r'.*\d.*', f):
                fullname = os.path.join(root, f)
                yield fullname
```
