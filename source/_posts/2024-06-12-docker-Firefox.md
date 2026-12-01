---
title: "docker安装在线版Firefox"
date: 2024-06-12 10:29:00
updated: 2024-09-27 17:19:28
cover: "/images/covers/docker.webp"
categories:
  - "docker"
tags:
  - "Firefox"
  - "docker"
  - "docker-compose"
  - "浏览器"
---

> Linux 服务器如果想使用浏览器可能需要安装一个桌面环境
> 太麻烦了，使用 docker 安装一个 fireFox 吧
> 浏览器中使用浏览器
> 推荐使用 docker-compose 安装

### 安装

```yml
version: '3.3'
services:
  firefox:
    image: jlesage/firefox
    container_name: firefox
    environment:
      - KEEP_APP_RUNNING=1
      - TZ=Asia/Shanghai
      - VNC_PASSWORD=password
      - DISPLAY_WIDTH=1366
      - DISPLAY_HEIGHT=768
    volumes:
      - ./config:/config:rw
    ports:
       - '5800:5800'
    shm_size: "1024m"
    restart: unless-stopped
```

详细配置看：https://github.com/jlesage/docker-firefox

### 中文乱码

通过 http://ip:5800 访问后发现中文全部乱码，

下载中文字体复制到 docker 中，看的也是网上的教程，可以下载阿里巴巴普惠体

```bash
docker cp AlibabaPuHuiTi-2-65-Medium.ttf 6e661fc2223f:/usr/share/fonts
```

> AlibabaPuHuiTi-2-65-Medium.ttf 为字体路径
> 6e661fc2223f 为容器 id 或者容器名
