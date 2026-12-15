---
title: "docker-compose 部署 gitlab"
date: 2024-06-14 15:06:00
updated: 2024-09-27 17:21:37
categories:
  - "Docker 与自托管"
tags:
  - "DNS"
  - "Docker"
  - "Docker Compose"
  - "GitLab"
  - "SSH"
---

## 1. 创建文件夹

```bash
mkdir gitlab && cd gitlab
vim docker-compose.yml
```

## 2. 编写 docker-compose.yml

```yaml
version: '3'

services:
  gitlab:
    image: 'twang2218/gitlab-ce-zh'
    container_name: 'gitlab'
    restart: always
    hostname: '192.168.1.180' # 部署机器的 IP，非容器 IP
    environment:
      TZ: 'Asia/Shanghai'
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://192.168.1.180' # GitLab Web UI 地址
        gitlab_rails['gitlab_shell_ssh_port'] = 2222 # SSH clone 代码地址
        unicorn['port'] = 8888 # GitLab 内部端口
    ports:
      - '80:80' # Web 80 端口
      # - '443:443' # Web 443 端口，本次未使用
      - '2222:22' # SSH 检出代码端口
    volumes:
      - ./etc:/etc/gitlab # GitLab 配置文件目录
      - ./data:/var/opt/gitlab # GitLab 数据目录
      - ./logs:/var/log/gitlab # GitLab 日志目录
```

## 3.执行

```bash
docker-compose up -d
```

首次启动可能需要一些时间，请耐心等待。

## 4. 访问 GitLab

访问 `http://192.168.1.103`，地址需要与 `docker-compose.yml` 中配置的 IP 或域名一致。

![image.png][1]

{% note color:amber 初始账号 首次设置新密码：`12345678`；默认账号为 `root`。 %}

![image.png][2]

  [1]: /uploads/2024/06/1241249677.png
  [2]: /uploads/2024/06/1138238042.png
