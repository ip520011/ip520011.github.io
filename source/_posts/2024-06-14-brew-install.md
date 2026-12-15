---
title: "brew install 安装指定版本软件"
date: 2024-06-14 14:25:00
updated: 2024-09-27 17:21:18
categories:
  - "开发与工具"
tags:
  - "GitHub"
  - "Homebrew"
  - "Python"
---

{% box color:blue 文章说明 %}
本文介绍如何使用 Homebrew 安装指定版本的软件，并以 `protobuf` 为例。
{% endbox %}

## 前言

在 macOS 下使用 Homebrew 安装软件时，默认会安装最新版本。需要旧版本时，Homebrew 并没有提供特别便捷的方式。

本文以 protobuf 为例讲解 brew install 如何安装指定版本软件。

## 安装

查找 `rb` 文件地址：

```bash
brew info protobuf
```

```text
==> protobuf: stable 21.5 (bottled), HEAD
Protocol buffers (Google's data interchange format)
https://github.com/protocolbuffers/protobuf/
/usr/local/Cellar/protobuf/3.17.3_1 (263 files, 19.3MB) \*
Poured from bottle on 2022-09-07 at 10:01:17
/usr/local/Cellar/protobuf/21.5 (279 files, 19MB)
Poured from bottle on 2022-09-07 at 09:40:56
From: https://github.com/Homebrew/homebrew-core/blob/HEAD/Formula/protobuf.rb
License: BSD-3-Clause
==> Dependencies
Build: python@3.10 ✘, python@3.9 ✘
==> Options
--HEAD
Install HEAD version
==> Caveats
Emacs Lisp files have been installed to:
/usr/local/share/emacs/site-lisp/protobuf
==> Analytics
install: 191,131 (30 days), 490,097 (90 days), 1,535,759 (365 days)
install-on-request: 46,962 (30 days), 111,247 (90 days), 316,495 (365 days)
build-error: 157 (30 days
```

从输出中可以找到 `protobuf.rb` 的地址：

https://github.com/Homebrew/homebrew-core/blob/HEAD/Formula/protobuf.rb

## 查找指定版本 rb 文件

在浏览器中打开上面的 `protobuf.rb` 地址，点击 **History**。

![image.png][1]

找到指定版本的 commit（这里以 3.19.4 为例），点击 commit 号查看文件。

![image.png][2]

点击 **View file** 查看文件内容。

![image.png][3]

点击 **Raw**。

![image.png][4]

## 保存 rb 文件

保存文件，并命名为 `protobuf.rb`。

![image.png][5]

这里以保存到桌面为例。

![image.png][6]

## 安装指定版本 protobuf

```bash
protoc --version
cd ~/Desktop
brew unlink protobuf
brew install ./protobuf.rb
protoc --version
```

版本应分别显示安装前和安装后的结果：

```text
libprotoc 3.21.5
libprotoc 3.19.4
```

![image.png][7]

## 小结

使用 Homebrew 安装其他指定版本软件时，也可以参考同样的流程。


  [1]: /uploads/2024/06/2867528870.png
  [2]: /uploads/2024/06/3700562164.png
  [3]: /uploads/2024/06/3930665824.png
  [4]: /uploads/2024/06/1762871398.png
  [5]: /uploads/2024/06/720931107.png
  [6]: /uploads/2024/06/1202744380.png
  [7]: /uploads/2024/06/414018697.png
