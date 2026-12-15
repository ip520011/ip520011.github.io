---
title: "一、使用docker-compose快速部署Prometheus+grafana环境"
date: 2024-06-18 09:13:00
updated: 2024-09-27 17:23:19
categories:
  - "监控与自动化"
tags:
  - "Docker"
  - "Docker Compose"
  - "Grafana"
  - "Prometheus"
---

{% box color:blue 文章背景 %}
由于最近公司服务频繁出问题，老板很生气，下面的人都很不好过，于是老大让加一下业务监控，来观察线上数据状态。但是由于 QA 环境数据量太少，所以自己搭建了一套环境做相关监控，并且写了个脚本模仿生产上的数据，还做了很多指标、写了一些 Grafana 的 PromQL 语法。网上的资料也很少，这里先补充环境搭建，监控脚本放到下一章。
{% endbox %}

## 准备工作

{% note color:amber 环境依赖 Docker 和 Docker Compose 请自行下载安装。 %}

### 创建数据目录

创建相关目录并授予权限。持久化目录需要 `777` 权限，否则容器可能启动失败：

```bash
cd ~ && mkdir prometheus && chmod 777 prometheus
cd prometheus && mkdir grafana_data prometheus_data && chmod 777 grafana_data prometheus_data
```

## 配置 docker-compose.yml

```yaml
version: "3.7"
services:
  node-exporter:
    image: prom/node-exporter:latest
    container_name: "node-exporter0"
    ports:
      - "9100:9100"
    restart: always
  prometheus:
    image: prom/prometheus:latest
    container_name: "prometheus0"
    restart: always
    ports:
      - "9090:9090"
    volumes:
      - "./prometheus.yml:/etc/prometheus/prometheus.yml"
      - "./prometheus_data:/prometheus"
  grafana:
    image: grafana/grafana
    container_name: "grafana0"
    ports:
      - "3000:3000"
    restart: always
    volumes:
      - "./grafana_data:/var/lib/grafana"
```

{% note color:amber 部署范围 Prometheus 主机需要部署以上全部容器，其他被监控主机只需要部署 `node-exporter`。 %}

## 配置 prometheus.yml

根据自己的服务器 IP 修改 `targets` 内容：

```yaml
global:
  scrape_interval:     15s # 默认抓取周期
  external_labels:
    monitor: 'codelab-monitor'
scrape_configs:
  - job_name: 'node-exporter' # 服务的名称
    scrape_interval: 5s
    metrics_path: /metrics # 获取指标的 URL
    static_configs:
      - targets: ['139.224.224.229:9100'] # 监听服务的 IP 和端口，需要修改为自己的 IP
```

## 启动服务

```bash
docker-compose up -d # 挂载目录需要权限，否则会启动失败
```

### 权限报错处理

如果启动时出现下面的“没有权限”错误：

```text
grafana0         | You may have issues with file permissions, more information here: http://docs.grafana.org/installation/docker/#migrate-to-v51-or-later
grafana0         | mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
grafana0         | GF_PATHS_DATA='/var/lib/grafana' is not writable.
grafana0         | You may have issues with file permissions, more information here: http://docs.grafana.org/installation/docker/#migrate-to-v51-or-later
grafana0         | mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
grafana0         | GF_PATHS_DATA='/var/lib/grafana' is not writable.
grafana0         | You may have issues with file permissions, more information here: http://docs.grafana.org/installation/docker/#migrate-to-v51-or-later
grafana0         | mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
grafana0         | GF_PATHS_DATA='/var/lib/grafana' is not writable.
grafana0         | You may have issues with file permissions, more information here: http://docs.grafana.org/installation/docker/#migrate-to-v51-or-later
grafana0         | mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
grafana0         | GF_PATHS_DATA='/var/lib/grafana' is not writable.
grafana0         | You may have issues with file permissions, more information here: http://docs.grafana.org/installation/docker/#migrate-to-v51-or-later
grafana0         | mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
```

需要为挂载目录授予权限：

```bash
chmod 777 grafana_data/ prometheus_data/ # 根据配置文件中的实际挂载目录修改
```

### 访问管理页面

- Prometheus：`http://服务器 IP:9090`，可以查看监控数据。
- Grafana：`http://服务器 IP:3000`，默认账号和密码均为 `admin`。

## 配置 Grafana

1. 点击齿轮图标，选择 **Data Sources**。

   ![image.png][1]

2. 点击 **Add data source**。

   ![image.png][2]

3. 填写 Prometheus 地址，可以使用 `IP:端口` 或 `主机名:端口`；使用主机名时需要配置 `hosts`。

   ![image.png][3]

4. 点击 **Save & test**。

   ![image.png][4]

5. 点击加号，选择 **Import**。

   ![image.png][5]

6. 输入模板号 `9276`，点击 **Load**；另一个模板号为 `8919`。

   ![image.png][6]
   ![image.png][7]

7. 模板导入完成。

   ![image.png][8]


  [1]: /uploads/2024/06/3017092047.png
  [2]: /uploads/2024/06/22938230.png
  [3]: /uploads/2024/06/3506493449.png
  [4]: /uploads/2024/06/1185991441.png
  [5]: /uploads/2024/06/4171744651.png
  [6]: /uploads/2024/06/211899825.png
  [7]: /uploads/2024/06/1785803345.png
  [8]: /uploads/2024/06/2179513943.png
