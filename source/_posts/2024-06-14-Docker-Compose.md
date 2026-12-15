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

## 什么是 Docker Compose？

Docker Compose 是一个单独的开源项目，可以高效管理和定义多个容器。

## 作用

批量编排 `web`、`redis`、`MySQL`、`Nginx` 等多个容器。

示例配置 `docker-compose.yml`：

```yaml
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

执行下面的命令即可启动全部容器：

```bash
docker-compose up
```

Compose：

- **服务（service）**：容器及应用，例如 `web`、`MySQL`、`Redis`。
- **项目（project）**：一组相互关联的容器。

## 安装

- 官方文档：https://docs.docker.com/compose/install/
- 国内镜像地址：http://get.daocloud.io/#install-compose

### 1. 下载

```bash
# 官方地址
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 国内镜像地址
curl -L https://get.daocloud.io/docker/compose/releases/download/1.29.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

# 下载完成后，检查 /usr/local/bin 目录中是否有 docker-compose 文件
```

### 2. 授权并验证

```bash
sudo chmod +x /usr/local/bin/docker-compose

# 显示版本号即表示安装成功
docker-compose version
```
