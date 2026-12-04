---
layout: post
title: "Excel 用 VLOOKUP 按键合并两个表"
description: "按 ID 从另一张工作表补齐列，解释精确匹配和固定查找范围。"
date: 2023-03-25 23:51:00 +0800
permalink: /notes/excel-merge/
categories: ["办公效率"]
tags: ["Office"]
---

假设当前表的 `B2` 是要查的 ID，`Sheet2` 的 B 列放 ID，C 列放要补齐的数据。可将下面的公式填到当前表的结果列，再向下填充：

```text
=VLOOKUP(B2,Sheet2!$B$2:$C$6,2,FALSE)
```

- `B2` 是当前行的查找值，向下填充会变成 `B3`、`B4`。
- `Sheet2!$B$2:$C$6` 是固定的查找范围。VLOOKUP 在范围的第一列找 ID。
- `2` 返回这个范围的第二列，也就是 Sheet2 的 C 列。
- `FALSE` 要求精确匹配。出现 `#N/A` 时，先检查 ID 是否存在，以及两张表的 ID 类型是否一致。

[原讨论](https://www.zhihu.com/question/37094976)
