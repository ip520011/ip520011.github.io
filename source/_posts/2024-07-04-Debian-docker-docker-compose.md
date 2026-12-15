---
title: "Debian安装docker和docker-compose"
date: 2024-07-04 21:18:00
updated: 2024-12-19 16:29:42
categories:
  - "Docker 与自托管"
tags:
  - "Debian"
  - "Docker"
  - "Docker Compose"
  - "Linux"
---

{% note color:blue 官方教程 Debian 安装 Docker 的官方文档：<https://docs.docker.com/engine/install/debian/>。 %}

## 方式一：一键安装

直接运行下面命令即可自动安装：

```bash
# 国外
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh

# 国内
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
systemctl start docker
```

## 方式二：Docker 官方源安装

Debian 官方版本库中不一定是最新的 Docker 安装包。为了保证使用最新版，这里从 Docker 官方库安装，适用于 Debian 9/10/11。

{% note color:amber 国内服务器 国内机器建议更换软件源，否则可能出现软件安装失败。 %}

### 1. 更换 APT 源

备份现有软件源：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list_bak
```

一般情况下，将 `/etc/apt/sources.list` 中 Debian 默认的 `http://deb.debian.org/` 替换为国内源即可：

```bash
# 中国科技大学
sudo sed -i 's/deb.debian.org/mirrors.ustc.edu.cn/g' /etc/apt/sources.list
# 网易云163
sudo sed -i 's/deb.debian.org/mirrors.163.com/g' /etc/apt/sources.list
# 阿里云
sudo sed -i 's/deb.debian.org/mirrors.aliyun.com/g' /etc/apt/sources.list
# 清华同方
sudo sed -i 's/deb.debian.org/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list
```

更新软件包列表：

```bash
sudo apt update
```

### 2. 安装依赖并添加 Docker 源

安装必备软件包：

```bash
apt install apt-transport-https ca-certificates curl gnupg2 software-properties-common
```

将 Docker 官方源的 GPG key 添加到系统中：

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
```

执行后输出 `OK` 表示添加成功。

添加 Docker APT 源：

```bash
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
```

用新添加的 Docker 软件源更新软件包索引：

```bash
apt update
```

### 3. 安装 Docker

安装 docker-ce：

```bash
apt install docker-ce -y
# 检查docker版本
docker --version
```

查看 Docker 是否正在运行，并设置开机自启：

```bash
systemctl status docker
systemctl start docker
systemctl enable docker
```

## 安装 docker-compose

```bash
apt install docker-compose -y
# 检查docker-compose 版本
docker-compose --version
```

## 添加 nameserver

1. 编辑 `/etc/resolv.conf`：

   ```bash
   sudo vim /etc/resolv.conf
   ```

2. 添加以下内容：

```bash
nameserver 8.8.8.8
nameserver 8.8.4.4
```

3. 查看修改后的文件：

   ```bash
   cat /etc/resolv.conf
   ```

   ```text
nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver 127.0.0.53
options edns0 trust-ad
   ```

## 设置 Docker 源

1. 编辑 `/etc/docker/daemon.json`：

   ```bash
   sudo vim /etc/docker/daemon.json
   ```

2. 写入需要的配置：

```json
{
  "registry-mirrors": [
    "https://dockerpull.org"
  ]
}
```

3. 重新加载 systemd 配置（可跳过）：

   ```bash
   sudo systemctl daemon-reload
   ```

4. 重启 Docker：

   ```bash
   sudo systemctl restart docker
   ```
