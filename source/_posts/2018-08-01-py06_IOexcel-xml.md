---
title: "IO的处理--Excel文件和XML文件"
date: 2018-08-01 05:53:50
updated: 2018-08-01 07:04:12
categories:
  - "开发与工具"
tags:
  - "Python"
  - "旧站归档"
---

## Python对Excel文件的操作

### 1. 需要三个主要的模块

- `xlrd`：读取 Excel 文件中的内容。
- `xlwt`：生成 Excel 文件。
- `xlutils`：复制和修改 Excel 文件。

### 2. 模块的基本使用

#### xlrd：读取 Excel

**`open_workbook()`**

- 函数格式：`open_workbook(文件名)`
- 返回值：Excel 对象
- 说明：打开指定的 Excel 文件，生成一个用于读取行、列及单元格内容的对象。

**`sheet_by_name()` / `sheet_by_index()`**

- 函数格式：`sheet_by_name(sheet页面名)` / `sheet_by_index(sheet页索引位，默认从 0 开始)`
- 返回值：sheet 页对象
- 说明：找到指定的 sheet 页，生成对应的 sheet 页对象，用于检索内部数据。

**`sheet.cell()`**

- 函数格式：`sheet.cell(rownum, colnum)`
- 返回值：指定行列的单元格对象；获取内容时调用 `value` 属性。
- 说明：通过指定行、列确定一个单元格。

#### xlwt：写入 Excel

**`Workbook()`**

- 函数名称：`Workbook()`
- 返回值：新创建的空白 Excel 对象
- 说明：生成一个不包含任何内容的 Excel 对象。

**`add_sheet()`**

- 函数名称：`add_sheet(sheet名字)`
- 返回值：新创建的 sheet 页对象
- 说明：新增一个空白的 sheet 页对象。

**`write()`**

- 函数名称：`write(row, col, value)`
- 返回值：无
- 说明：向指定行列的单元格写入 `value`。

#### xlutils：复制和修改 Excel

**`copy()`**

- 函数格式：`copy(Excel对象)`
- 返回值：指定对象的副本
- 说明：在 Python 中修改 Excel 时，先生成副本，修改后再保存。

**`get_sheet()`**

- 函数格式：`get_sheet(索引位)`
- 返回值：指定对象副本中的 sheet 页
- 说明：实际修改的数据位于 sheet 页中，因此需要先获取指定 sheet 页。

例题：

```python
import xlwt  # 写Excel文件，选用该模块
import xlrd  # 读取Excel文件，选用该模块
from xlutils.copy import copy
def saveExcel(title,data):
    # 生成Excel对象
    wbt = xlwt.Workbook()
    # 生成一个sheet页
    sheet = wbt.add_sheet('人员信息表')

    for i in range(len(title)):
        sheet.write(0,i,title[i])

    for m in range(len(data)):
        for n in range(len(data[m])):
            sheet.write(m+1,n,data[m][n])

    wbt.save('person.xls')

def readExcel(bookname,sheetname):
    # 打开Excel文件
    wb = xlrd.open_workbook(bookname)
    sheet = wb.sheet_by_name(sheetname)
    # for rownum in range(sheet.nrows):
        # print(sheet.row_values(rownum))
    for rownum in range(sheet.nrows):
        msg = ''
        for colnum in range(sheet.ncols):
            msg += str(sheet.cell(rownum,colnum).value)
        print(msg)

def updateExcel(bookname,sheetname):
    wb = xlrd.open_workbook('person.xls')
    sheet = wb.sheet_by_name('人员信息表')
    # sheet.write(1,0,'小斌斌')
    # wb.save('person.xls')
    new_wb = copy(wb)  # 将原有的Excel表，拷贝一个新的副本
    new_sheet = new_wb.get_sheet(0)  # 重新再新的Excel中获得sheet页
    new_sheet.write(1,0,'夏斌')
    new_wb.save('person_new.xls')


if __name__ == '__main__':
    # 作为Excel表中的标题名称
    title = ['姓名','年龄','性别','出生年月','家庭住址','婚姻状况','身份证号码']
    # 生成Excel中的数据
    data = [
        ['小文',22,'女','19980101','不详','不详','411522199511056916'],
        ['小斌斌',21,'男','19981010','河南省郑州市','未婚','411522199011023613'],
        ['丹丹',22,'女','19980210','河南省信阳市','未婚','411522199611063615']
    ]
    saveExcel(title,data)
    bookname = 'person.xls'
    sheetname = '人员信息表'
    readExcel(bookname,sheetname)
    updateExcel(bookname,sheetname)
```

## Python对XML文件的解析

### 1. XML解析的两种方式：DOM与SAX

DOM：文档对象模型，是Python处理XML文件的标准模式。一个DOM的解析器在解析XML文档时 ，一次性读入整个文档，把文档中的所有元素（标签和文本）保存在内存中的一个树形结构，然后我们可以利用DOM提供的各种函数，来读取或修改文档中的内容。

SAX：是一种时间驱动的API，利用SAX解析XML 。主要使用解析器负责读取XML文档，并向事件处理器发生事件，比如：元素开始、元素结束。常用在1）大型文档的处理，2）只需要文件的部分内容，或者从文件中得到特定的部分3）建立自己的对象模型。

DOM 与 SAX 对比：

1. DOM 解析需要把整个文档读入内存，并将所有元素保存到树形结构中。因此可以根据树形结构导航到任意节点，获取相关内容。
2. SAX 解析采用边读入、边解析的方式，不需要一次性读入全部文档内容，只读入一部分即可。边读入边解析的工作方式能够适应大文件解析，提高解析效率。

### SAX解析文件步骤

1. 创建解析器：`parser = sax.make_parser()`
2. 读取 XML 文档：`xml.sax.parse(xmlfile)`
3. 设置 `ContentHandler` 对象，并重写 `startDocument`、`endDocument`、`startElement`、`endElement` 方法：
   - `startDocument()`：文档载入时调用，表示文档开始。
   - `endDocument()`：解析器到达文档结尾时调用。
   - `startElement(name, attrs)`：遇到 XML 标签时调用，`name` 是标签名，`attrs` 是标签的属性字典。
   - `endElement(name)`：遇到 XML 标签结束时调用，`name` 是标签名。
4. 使用 SAX 解析文件时，需要为解析器配置 `ContentHandler`，定义如何解析标签以及处理标签间文本内容的业务逻辑：

   ```python
   carhandler = CarHandler()
   parser.setContentHandler(carhandler)
   ```

例题：

```python
from xml.etree import ElementTree
tree = ElementTree.parse('test.xml')
root = tree.getroot()  # 获取到根节点
# for child in root:
#     print('遍历root',child.tag,'---------->',child.attrib)
#     for node in child:
#         print('遍历child',node.tag,'---------->',node.text)

# 运用递归
def parseXML(element):
    if len(element) > 0:
        for child in element:
            if child.tag != 'car':
                print(child.tag,'---------->',child.text)
            parseXML(child)
parseXML(root)
```
