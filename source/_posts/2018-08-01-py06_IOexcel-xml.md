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

### 1、需要三个主要的模块

xlrd:用来读取Excel文件中的内容  
xlwt：用来生成Excel文件  
xlutils：用来实现Excel文件的复制

### 2、

#### 首先：xlrd

open\_workbook()  
函数格式：open\_workbook(文件名)  
返回值：返回Excel对象  
说明：打开指定的Excel文件，生成一个Excel对象用来实现读取行、列及单元格内容

函数格式：sheet\_by\_name(sheet页面名)/sheet\_by\_index(sheet页索引位，默认从0开始)  
返回值：sheet页对象  
说明：找到指定的sheet页，生成一个对应的sheet页对象，对其内部的数据进行检索

函数格式：sheet.cell(rownum,colnum)  
返回值：返回指定行列的单元格对象，如果要获取其中的内容，调用value属性。  
说明：通过指定行、列，能够确认一个单元格。

#### 其次：xlwt

函数名称：Workbook()  
返回值：返回一个新创建的Excel空对象  
说明：该函数用来生成一个Excel对象，但是该对象没有任何内容

函数名称：add\_sheet(sheet名字)  
返回值：返回一个新创建的sheet页对象  
说明：该函数用来新增一个空的sheet页对象

函数名称：write(row, col, value)  
返回值：无  
说明：对指定的行列单元格内，写入value内容。

#### 最后：xlutils

函数格式：copy(Excel对象)  
返回值：返回一个指定对象的副本  
说明：在Python中对Excel的修改，都是生成一个对应的副本，修改后保存。

函数格式：get\_sheet(索引位)  
返回值：返回一个指定对象副本中的sheet页  
说明：我们实际修改的数据，都是位于sheet页中。因此要获取到指定的sheet页。

例题：

```bash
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

### 1、XML解析的两种方式：DOM与SAX

DOM：文档对象模型，是Python处理XML文件的标准模式。一个DOM的解析器在解析XML文档时 ，一次性读入整个文档，把文档中的所有元素（标签和文本）保存在内存中的一个树形结构，然后我们可以利用DOM提供的各种函数，来读取或修改文档中的内容。

SAX：是一种时间驱动的API，利用SAX解析XML 。主要使用解析器负责读取XML文档，并向事件处理器发生事件，比如：元素开始、元素结束。常用在1）大型文档的处理，2）只需要文件的部分内容，或者从文件中得到特定的部分3）建立自己的对象模型。

dom与sax对比：  
1、DOM解析需要读取整个文档到内存中，并且将所有元素保存到树形结构。那也就意味着，可以根据树形结构导航到任意节点，获取其相关内容。  
2、SAX解析文档，将文档边读入，边解析的方式，不需要一次性读入全部文档内容，只需要读入一部分即可。同时，因为其边读入边解析的工作方式，能够适应大文件的解析，提高解析效率。

### SAX解析文件步骤：

1、创建解析器  
parser = sax.make\_parser()  
2、读取xml文档  
xml.sax.parse(xmlfile)  
3、设置ContentHandler对象，重写startDocument、endDocument、startElement、endElement方法

startDocument():文档载入时调用，文档开始  
endDocument()：当解析器达到文档结尾时调用

startElement(name,attrs):当遇到XML标签时调用，name是标签的名字，attrs标签的属性字典  
endElement(name):当遇到XML标签结束时调用，name是标签名  
4、使用SAX解析文件，需要为解析器配置ContentHandler，定义了如何解析标签，以及处理标签间文本内容的业务逻辑。  
carhandler = CarHandler()  
parser.setContentHandler(carhandler)

例题：

```bash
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
