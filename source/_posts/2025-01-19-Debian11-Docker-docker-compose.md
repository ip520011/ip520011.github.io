---
title: "Debian11安装Docker及docker-compose教程（国内版）"
date: 2025-01-19 11:32:00
updated: 2025-01-19 11:43:08
tags:
  - "Debian"
  - "Docker"
  - "Docker Compose"
  - "GitHub"
  - "Linux"
  - "Nginx"
categories:
  - "Docker 与自托管"
---

{% note color:blue 官方文档 国外版教程见 Docker 官方文档：<https://docs.docker.com/engine/install/debian/>。 %}

## 系统环境

Debian 11。

查看系统版本：

```bash
cat /etc/os-release
```

输出示例：

```text
PRETTY_NAME="Debian GNU/Linux 11 (bullseye)"
NAME="Debian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/
```

## 使用 apt 源进行安装

{% note color:amber 安装提示 Debian 12 的安装方法见华为云官方文档。 %}

```bash
# 添加Docker官方GPG密钥
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg software-properties-common
sudo install -m 0755 -d /etc/apt/keyrings

# 2024/08/05更新，阿里云限速了，拉取很慢，不推荐，切换为华为云
# 注意区分是amd64还是arm64，这里是amd64
curl -fsSL https://mirrors.huaweicloud.com/docker-ce/linux/debian/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://mirrors.huaweicloud.com/docker-ce/linux/debian $(lsb_release -cs) stable"


###### 阿里云镜像源，限速不推荐
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/debian/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://mirrors.aliyun.com/docker-ce/linux/debian $(lsb_release -cs) stable"
######


sudo apt-get update
```

## 安装 docker-ce

```bash
apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
# 验证安装是否成功
docker -v
```

## 配置 docker 国内镜像和参数设置

{% box color:amber 镜像加速说明 %}
2024.6 国内镜像加速服务一夜之间全被干掉了（🤣 我们 XX 真是太自信、太伟大了）。请自建镜像加速服务，可参考：

- <https://github.com/dqzboy/Docker-Proxy>
- <https://github.com/motao123/built-docker>

~~阿里云 Docker 镜像控制台地址：<https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors>~~
{% endbox %}

```bash
vim /etc/docker/daemon.json
```

将以下内容添加到 `daemon.json`：

```json
{
  "registry-mirrors": [
    "你的加速服务地址"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

- `registry-mirrors` 中配置了 Docker 镜像加速地址。
- `log-driver` 将日志写入 `json-file`，这是默认值。
- `log-opts` 设置日志大小：`max-size=10m` 表示单个容器日志上限为 10M；`max-file=3` 表示一个容器保留三个日志，分别是 `id+.json`、`id+1.json`、`id+2.json`。

设置完成后重启 Docker：

```bash
systemctl restart docker
# 验证是否设置成功
docker info
```

拉取一个镜像进行测试：

```bash
# 使用 time 统计所花费的总时间
time docker pull nginx:latest
# 创建一个新的容器测试下
docker run --rm nginx:latest
```

## 安装 docker-compose（可选）

{% note color:amber 可选安装 如果已经安装 `docker-compose-plugin`，就不需要再安装这里的独立版本。由于网络问题，国内无法下载时需要手动下载并上传到服务器，自行替换最新版本。 %}

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/v2.23.3/docker-compose-linux-x86_64" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
# 验证安装
docker-compose --help
```
