---
layout: post
title: "Python 读写文本、JSON、CSV 和 Excel"
description: "用具体代码示例比较几种常见文件格式的读写方式。"
date: 2023-03-27 16:15:00 +0800
permalink: /notes/python-file/
categories: ["Python"]
tags: ["Python"]
---

*Notion 导出未包含本页创建日期，归档日期沿用所属笔记。*

## JSON

在python中，JSON模块提供以下四个功能，

dumps、dump、loads、load。 其中

**dumps**

把数据类型转换成字符串

**dump**

把数据类型转换成字符串并存储在文件中

**loads**

把字符串转换成数据类型

**load**

把文件打开从字符串转换成数据类型

**字典转化为JSON并写入**

```bash
import json
# 创建字典
info_dict = {'name': 'Joe', 'age': 20, 'job': 'driver'}
# dumps 将数据转换成字符串
info_json = json.dumps(info_dict,sort_keys=False, indent=4, separators=(',', ': '))
# 显示数据类型
print(type(info_json))
f = open('info.json', 'w')
f.write(info_json)
```

**读取JSON文件，并转化为字典**

```bash
# JSON到字典转化
f2 = open('info.json', 'r')
info_data = json.load(f2)
print(info_data)
# 显示数据类型
print(type(info_data))
```

```bash
def transfor_dict_json(dics,path):
    info_json = json.dumps(dics,sort_keys=False, indent=4, separators=(',', ': '))
    # 显示数据类型
    print(type(info_json))
    # path = 'Property/info.json'
    f = open(path, 'w')
    f.write(info_json)

def read_json(path):
    # JSON到字典转化
    f2 = open(path, 'r')
    info_data = json.load(f2)
    print(info_data)
    # 显示数据类型
    print(type(info_data))
```

## **list**

**write and read**

```bash
# write
f2 = open(output+'/ordinary_samples.txt',"w")
f2.write(str(samples))
f2.close()

# read
samples = eval(open(output+'/ordinary_samples.txt','r').read())
```

## csv

```bash
# importing pandas as pd
import pandas as pd


# list of name, degree, score
nme = ["aparna", "pankaj", "sudhir", "Geeku"]
deg = ["MBA", "BCA", "M.Tech", "MBA"]
scr = [90, 40, 80, 98]

# dictionary of lists
dict = {'name': nme, 'degree': deg, 'score': scr}

df = pd.DataFrame(dict)

# saving the dataframe
df.to_csv('GFG.csv')

# read
pd.read_csv(path)
```
