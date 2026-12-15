---
title: "控制语句--条件&循环"
date: 2018-07-14 08:26:37
updated: 2018-07-14 01:16:56
categories:
  - "开发与工具"
tags:
  - "Python"
  - "旧站归档"
---

## 1. 条件语句

```python
单判断：
if 条件:
   代码
双分支：
if 条件：
   代码
else:
   代码
多分支：
if 条件：
   代码
elif 条件：
   代码
elif 条件：
   代码
...
else:
   代码
```

## 2. 逻辑运算符： and、or、not

and:左右两端都是布尔型，其结果也为布尔型.当左右两端的值都为True，其结果才为True，有一方为False，其结果一定为False.  
or:左右两端都是布尔型，其结果也为布尔型.当左右两端的值有一方为True时，其结果就为True，只有在双方都为False时，其结果才为False.  
not：属于单目运算，其结果也是布尔型.其作用就是求反，如果变量为True，结果为False，如果为False，其结果为True.  
逻辑运算、比较运算常用在条件中使用.同时，这两种运算符经常配合使用.

## 3. 循环控制语句

for循环  
第一种：（推荐）

```text
for 变量 in 集合：
    代码
```

说明：这种循环方式，我们称为快速迭代循环，能够对集合数据进行遍历.  
注意：这种方式只能用在集合数据上，比如：字符串、列表、元组、字典等内容.  
例如：

```python
string1 = 'hello world'
for item in string1:
	print(item)
h
e
l
l
o

w
o
r
l
d
```

第二种：传统式，配合range()函数使用.通过range()函数指定了循环的范围.

```python
for i range(循环次数):
    代码
```

说明：这种循环方式，采用指定循环次数，对目标集合进行遍历.其做法主要是让循环与集合的下标同步，在循环次数时一同取出集合指定下标的对应值.  
range()函数：  
函数格式：

```text
range(stop) :缺省情况下，表示从0开始，循环n次
range(star,stop[,step])
```

其中，star：循环开始的值，stop：循环次数，step：循环步长.注意此处循环，会根据stop中的值循环规定的次数，但是显示时会从start位置开始.  
例如：

```python
for i in range(3,10):
	print(i,end=' ')
3 4 5 6 7 8 9 
for i in range(5,10):
	print(i,end=' ')
5 6 7 8 9 
range(1,10)
```

for循环的常用方式：嵌套

```python
for i in range(次数):

    for j in range(次数):
```

注意：在这种嵌套表示的过程中，变量的位置尤为重要，通用原则为：如果变量的值需要通过外层循环来获取或生成，那么我们可以将其设为全局变量，即与外层循环for同等级的变量，如果变量需要在内层循环中生成或获取，我们通常会在外循环中声明，即与内循环同级.  
while循环  
格式：

```python
while 条件：
           代码
```

### break与continue

break：当满足指定条件时，break表示中断（中止）此循环，如果循环外部还有其他代码则继续向下执行.  
continue：当满足指定条件时，continue表示结束本次循环，开始下一次循环.注意continue并没有退出循环.  
同时，这两个关键字都是必须配合循环语句来使用，不能单独用在其他地方，比如：if
