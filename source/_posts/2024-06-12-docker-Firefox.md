---
title: "docker安装在线版Firefox"
date: 2024-06-12 10:29:00
updated: 2024-09-27 17:19:28
categories:
  - "Docker 与自托管"
tags:
  - "浏览器"
  - "Docker"
  - "Docker Compose"
  - "Firefox"
  - "GitHub"
  - "Linux"
---

{% box color:blue 文章说明 %}
Linux 服务器若要直接使用浏览器，通常需要安装桌面环境。更简单的方式是通过 Docker 运行在线版 Firefox，并使用 Docker Compose 部署。
{% endbox %}

## 安装配置

```yaml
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

完整配置说明见 [jlesage/docker-firefox](https://github.com/jlesage/docker-firefox)。

## 修复中文乱码

通过 `http://IP:5800` 访问后，如果页面中的中文全部乱码，可以将中文字体复制到容器中。这里使用阿里巴巴普惠体：

```bash
docker cp AlibabaPuHuiTi-2-65-Medium.ttf 6e661fc2223f:/usr/share/fonts
```

{% note color:amber 参数说明 第一个路径是字体文件所在位置；`6e661fc2223f` 是容器 ID，也可以替换成容器名。 %}
