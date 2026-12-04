---
layout: post
title: "Python 的 == 和 is 有什么区别"
description: "用列表和 None 示例区分值相等和对象身份。"
date: 2023-03-27 16:15:00 +0800
permalink: /notes/attention/
categories: ["Python"]
tags: ["Python"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

在 Python 里，`==` 比较值是否相等，`is` 比较两个变量是否引用同一个对象。

```python
a = [1, 2]
b = [1, 2]
c = a

assert a == b
assert a is not b
assert a is c
```

这里 `a` 和 `b` 是两个内容相同的列表。修改 `c` 会改变 `a`，因为它们引用同一个列表。

比较普通数值、字符串或容器里的值时用 `==`。检查对象是否为 `None` 时，用 `value is None`。
