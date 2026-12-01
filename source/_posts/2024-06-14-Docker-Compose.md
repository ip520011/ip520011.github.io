---
title: "Docker Compose - 安装"
date: 2024-06-14 14:19:00
updated: 2024-09-27 17:20:00
categories:
  - "Docker 与自托管"
tags:
  - "Docker"
  - "Docker Compose"
  - "GitHub"
  - "MySQL"
  - "Nginx"
  - "Redis"
---

### 什么是 Docker Compose？

Docker Compose 是一个单独的开源项目，Docker Compose 可以高效管理和定义多个容器

### 作用

批量容器编排 web 服务、redis、mysql、nginx 等等多个容器

./docker-compose.yml

```yml
version: '3.1'
services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
      - logvolume01:/var/log
    links:
      - redis
      - mysql
  redis:
    image: redis
  mysql:
    image: mysql
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example
```

docker-compose up 一键启动多个容器

Compose：

- 服务 service，容器、应用。（web、mysql、redis）
- 项目 Project。一组关联的容器

### 安装

官方文档：https://docs.docker.com/compose/install/
国内镜像地址网站：http://get.daocloud.io/#install-compose

1、下载

```bash
# 这个是官方地址，可能比较慢，推荐使用下面的国内镜像地址

sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 国内镜像地址

curl -L https://get.daocloud.io/docker/compose/releases/download/1.29.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

# 下载完之后可以看下 /usr/local/bin 这个目录有没有 docker-compose 这个文件
```

2、授权

```bash
# 给 docker compose 目录授权

sudo chmod +x /usr/local/bin/docker-compose

# 查看一下 version，显示有版本号那就说明安装成功了

docker-compose version
```
