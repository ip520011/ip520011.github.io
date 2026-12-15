---
title: "docker-compose快速安装typecho"
date: 2024-06-11 15:47:00
updated: 2024-11-28 15:30:13
categories:
  - "建站"
tags:
  - "DNS"
  - "Docker"
  - "Docker Compose"
  - "SQLite"
  - "Typecho"
---

## 编写 docker-compose.yml

```yaml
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

## 启动 Typecho

```bash
docker compose up -d
```

## 初始化 Typecho

1. 在浏览器中打开 `域名或 IP:端口`。
2. 填写个人信息；数据库类型选择 `SQLite`，数据库文件选择 `typecho.db`。

{% note color:amber 权限问题 如果数据库写入失败，执行 `chmod -R 777 app/usr/`。 %}
