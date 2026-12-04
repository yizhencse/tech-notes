---
layout: post
title: "EXCEL 按列值合并"
date: 2023-03-25 23:51:00 +0800
permalink: /notes/excel-merge/
categories: ["办公效率"]
tags: ["Office"]
---

[EXCEL中如何实现两个表格之间的数据自动匹配、补全合并成一个表格？ - 知乎](https://www.zhihu.com/question/37094976)

套用格式后，函数如下：

=VLOOKUP(B2,SHEET2!$B$2:$C$6,2,FALSE)

1. “=VLOOKUP”是函数名；
2. “B2”代表当前表格中的[B列](https://www.zhihu.com/search?q=B%E5%88%97&search_source=Entity&hybrid_search_source=Entity&hybrid_search_extra=%7B%22sourceType%22%3A%22answer%22%2C%22sourceId%22%3A70734204%7D)第2行的数据，也就是要在Sheet2中查找与B2相同的数据；
3. “Sheet2!”是代表表格），“!”不能丢，有了叹号电脑才知道你指的是表格2，否则应该会报错；
4. “$B$2:$C$6”代表在Sheet2表格内B2到C6的2*5这样的一个查找范围；
5. “2”代表B2到C6这个范围里的第几列，也就是第二列，如果填“1”那就是第一列，以此类推；
6. “FALSE”不知道为什么，本着只知其然不知其所以然的态度，照着填上就可以了。
