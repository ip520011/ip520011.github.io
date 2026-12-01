---
title: "docker-compose快速安装typecho"
date: 2024-06-11 15:47:00
updated: 2024-11-28 15:30:13
cover: "/images/covers/docker.webp"
categories:
  - "docker"
  - "linux"
  - "typecho"
tags:
  - "docker-compose"
  - "sqlite"
  - "typecho"
---

## 1.编辑 docker-compose.yml 文件：

```yml
version: "3"

services:
  typecho:
    container_name: typecho
    image: joyqi/typecho:nightly-php8.2-apache
    restart: always
    ports:
      - "8000:80"
    environment:
      TYPECHO_DB_TYPE: sqlite
      TYPECHO_DB_FILE: /app/usr/typecho.db
    volumes:
      - ./app:/app
    networks:
      - typecho-network

networks:
  typecho-network:
    driver: bridge

```

### 2.运行 Typecho

```bash
docker compose up -d
```

1. 浏览器打开网址：域名或 IP:端口

2. 填写个人信息数据库地址这个字段用 sqlite，数据库选择 typecho.db

> 注: 如果数据库写入失败，则执行 chmod -R 777 app/usr/
