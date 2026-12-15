---
title: "开箱即用！一款注重隐私、安全可控的IOS自定义通知推送工具——Bark，配合Uptime Kuma搭建网站监控！"
date: 2025-01-22 11:42:00
updated: 2025-01-22 13:12:51
tags:
  - "Bark"
  - "Debian"
  - "DNS"
  - "Docker"
  - "Docker Compose"
  - "GitHub"
  - "Nginx"
  - "Uptime Kuma"
  - "VPS"
categories:
  - "监控与自动化"
---

## 1. 前言

{% box color:blue 转载说明 %}
本文转载咕咕的文章，感谢咕咕大大。

原文地址：<https://blog.laoda.de/archives/docker-compose-install-bark>
{% endbox %}

免费、简单、安全，开箱即用。

## 2. 项目展示

直接丢几个图：

![m67cszu6.png](/uploads/2025/01/1120448029.png)

### 特点

- 免费、轻量！简单调用接口即可给自己的 iPhone 发送推送。
- 依赖苹果 APNs，及时、稳定、可靠。
- 不会消耗设备电量，基于系统推送服务与推送扩展，APP 本体不需要运行。
- 隐私安全，可以通过一些方式确保包括作者本人在内的所有人都无法窃取隐私。

## 3. 相关地址

- GitHub 官方仓库：<https://github.com/Finb/bark-server>
- 官方文档：<https://bark.day.app/>
- 作者博客：<https://day.app/2018/06/bark-server-document/>

## 4. 搭建环境

- 服务器：~~腾讯香港轻量应用服务器 24 元 / 月 VPS 一台~~ 咕咕自己搭建用的是硅谷的腾讯轻量应用服务器 ，（这次最好选 非大陆的，而且线路还不错的机器）如果是小白刚开始玩的话，也可以选择 莱卡云 美国 CN2 GIA 的服务器，（莱卡云服务器介绍：点击查看）或者 Racknerd 的高性价比服务器（注意地区选美国西部城市的）
- 系统：Debian 11 （DD 脚本 非必需 DD，用原来的系统也 OK，之后教程都是用 Debian 或者 Ubuntu 搭建～）
- 安装好 Docker、Docker-compose（相关脚本）
- 【非必需但建议】域名一枚，并做好解析到服务器上（域名购买、域名解析 视频教程）
- 【非必需】提前安装好宝塔面板海外版本 aapanel，并安装好 Nginx（安装地址）
- 【非必需本教程选用】安装好 Nginx Proxy Manager（相关教程）

{% note color:amber 服务器要求 内存建议 1 GB，能安装 Docker 即可。 %}

## 5. 搭建视频

### YouTube

视频地址：<https://youtu.be/Pfrla3su_Js>

### 哔哩哔哩

哔哩哔哩：<https://www.bilibili.com/video/BV1qP411e7Qm/>

## 6. 搭建方式

如果使用的不是腾讯云轻量应用服务器，可以直接跳到“安装 Docker 与 Nginx Proxy Manager”部分。

### 安装系统（腾讯云轻量应用服务器）

![m67cuf7z.png](/uploads/2025/01/3439734934.png)

腾讯云轻量服务器最大的特点就是“轻量”，相比 CVM，更适合小白上手。这里直接选择 Docker 基础镜像，可以省去后面安装 Docker 的步骤。~~如果你非要用国内服务器，这里安装的 Docker 镜像还会配置国内镜像源，加速访问 Docker 镜像资源。~~ 不建议使用国内服务器。

### 登录（腾讯云轻量应用服务器）

![m67curjj.png](/uploads/2025/01/218201338.png)
![m67cuw3r.png](/uploads/2025/01/528575905.png)
![m67cv1w8.png](/uploads/2025/01/1603754311.png)

### 安装 Docker 与 Nginx Proxy Manager

可以直接参考这篇内容：<https://iwanlab.com/nginx-proxy-manager/>

### 创建安装目录

创建一下安装的目录：

```bash
sudo -i
mkdir -p /root/data/docker_data/bark
cd /root/data/docker_data/bark
```

```bash
vim docker-compose.yml
```

切换英文输入法，按 `i` 进入编辑模式：

```yaml
version: '3.8'
services:
  bark-server:
    image: finab/bark-server
    container_name: bark-server
    restart: always
    volumes:
      - ./data:/data
    ports:
      - "8090:8080"  # 左边的8090可以自行修改成服务器上没有使用的端口
```

修改完成后切换成英文输入法，按 `Esc`，然后输入 `:wq` 保存并退出。

### 打开服务器防火墙（非必需）并访问网页

打开防火墙的 `8090` 端口。

以腾讯云为例（部分服务商没有自带面板防火墙，可以跳过此步）：

![m67cvfb3.png](/uploads/2025/01/3501463386.png)
![m67cvjx3.png](/uploads/2025/01/3578480424.png)

图中示例填写的是 `5230`，备注是 `memos`。这里填写 `8090`，备注填写 `bark`，然后确定即可。如果修改过 `docker-compose.yml` 中的端口，例如改成 `9009`，防火墙端口也要同步修改为 `9009`。

![m67cvxuh.png](/uploads/2025/01/1150514751.png)

查看端口是否被占用，以 `8090` 为例：

```bash
lsof -i:8090  #查看 8090 端口是否被占用，如果被占用，重新自定义一个端口
```

如果没有任何输出，表示端口未被占用，可以继续下面的操作。

如果出现下面的提示：

```text
-bash: lsof: command not found
```

安装 `lsof`：

```bash
apt install lsof  #安装 lsof
```

如果端口已被占用，可以修改端口，例如改成 `8081`。注意 `docker-compose.yml` 和防火墙中的端口都要同步修改。

最后启动服务：

```bash
cd /root/data/docker_data/bark    # 来到 dockercompose 文件所在的文件夹下

docker-compose up -d # 启动
```

理论上可以通过 `http://IP:8090/ping` 访问。

{% box color:amber 访问检查 %}
1. 如果不知道服务器 IP，可以在命令行输入 `curl ip.sb`，会显示当前服务器的 IP。
2. 如果无法访问，请再次检查宝塔面板防火墙和服务商后台防火墙是否已放行对应端口。
{% endbox %}

![m67cw77e.png](/uploads/2025/01/2562324357.png)

出现 `code:200` 代表安装成功。

### 关于域名与 HTTPS

由于这涉及个人消息，非常需要 HTTPS，网页会更安全。

NameSilo 上 `.xyz` 后缀的域名一年只需 7 元，可以年抛。冷知识：NameSilo 上 6 位数字的 `.xyz` 续费一直是 `0.99` 美元。

如果想要长期使用，建议购买 `.com` 后缀域名，更加正规一些。输入 `laodade` 可以获得 1 美元优惠（现在是否仍有效未知）。

NameSilo 自带隐私保护，咕咕一直在用这家，价格在注册商里也比较低，而且没有太多额外套路；缺点是后台界面比较老旧。

【域名购买】Namesilo 优惠码和域名解析教程（附带服务器购买推荐和注意事项）

下面开始配置反向代理。

## 7. 反向代理

我们要用域名而不是 IP+端口的方式来访问我们的服务！

### 利用 Nginx Proxy Manager

添加反向代理前，请确保已完成域名解析。不会的话可以参考前文的域名购买与域名解析教程。

![m67cwkat.png](/uploads/2025/01/1146498116.png)

然后登录 Nginx Proxy Manager。不会安装的话，可以参考前文的安装教程。

{% note color:amber 端口占用 Nginx Proxy Manager（以下简称 NPM）会使用 80 和 443 端口，因此本机不能有其他程序占用这两个端口，例如已有 Nginx。 %}

配置示例如下：

![m67cws1r.png](/uploads/2025/01/3558486886.png)
![m67cwyf4.png](/uploads/2025/01/1566065024.png)

{% note color:amber 填写参数 注意填写对应的域名、IP 和端口。按照本文配置，端口应为 `8090`。 %}

IP 填写：

如果 Nginx Proxy Manager 和 bark 在同一台服务器上，可以在终端输入：

```bash
ip addr show docker0
```

查看对应的 Docker 容器内部 IP。

![m67cx4j4.png](/uploads/2025/01/1452351362.png)

否则直接填 bark 所在的服务器 IP 就行。

![m67cx9m3.png](/uploads/2025/01/2826048931.png)

再次打开配置页面，勾选这些选项：

![m67cxfcc.png](/uploads/2025/01/1599000357.png)

然后就可以通过域名访问了。

### 利用宝塔面板

发现还是有不少小伙伴习惯用宝塔面板，这边也贴一个宝塔面板的反代配置：

直接新建一个站点，不创建数据库，不使用 PHP，选择纯静态即可。

然后打开下面的配置，修改 Nginx 配置：

![m67cxo82.png](/uploads/2025/01/2367342580.png)
![m67cxrw1.png](/uploads/2025/01/4000751679.png)

代码如下：

```nginx
location / {
  proxy_pass http://127.0.0.1:8090/; # 注意改成你实际使用的端口
  rewrite ^/(.*)$ /$1 break;
  proxy_redirect off;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header Upgrade-Insecure-Requests 1;
  proxy_set_header X-Forwarded-Proto https;
}
```

此方法对 90% 的反向代理都能生效，配置完成后就可以通过域名访问。

有同学可能会问，为什么不直接用宝塔自带的反向代理功能。

![m67cy1mi.png](/uploads/2025/01/791079943.png)

也可以，不过咕咕自己之前遇到过多个网站需要反向代理时，在这里设置会报错的情况。

所以后来就不用了，直接用上面的方法来操作了。

## 8. 使用教程

参考视频或官方文档：<https://bark.day.app/#/tutorial>。

### iOS

在 App Store 里找到 Bark。

打开 APP，默认指向官方服务器 `api.day.app`。点击右上角的 `+` 号，添加前面搭建的私有服务器：

![m67cy8z5.png](/uploads/2025/01/523080334.png)

在 APP 端填入服务器 IP 或域名：

![m67cyesi.png](/uploads/2025/01/822891129.png)

添加成功后，允许发送消息通知：

![m67cyj74.png](/uploads/2025/01/1190214132.png)

点击中间的“注册设备”：

![m67cyp0l.png](/uploads/2025/01/1788691698.png)

页面会显示不同内容的发送格式：

```text
# 推送内容
https://bark.gugu.ovh/Xy4ssdd2pARjLfFY/这里改成你自己的推送内容

# 推送标题
https://bark.gugu.ovh/Xy4ssdd2pARjLfFY/推送标题/这里改成你自己的推送内容
```

![m67cywr0.png](/uploads/2025/01/3710054059.png)

其中域名后面的一串字符 `Xy4ssdd2pARjLfFY` 是标识设备的唯一码。别人知道这个码，并且知道你的域名，就可以向你推送消息，所以要注意保管，不要泄露。

接下来可以使用命令行、API 调试工具或 Chrome 插件向 iPhone 发送消息。

### Chrome

Chrome 插件：

![m67cz3r1.png](/uploads/2025/01/4270524050.png)

安装完成后，点击浏览器上的插件图标，会弹出提示：

![m67cz911.png](/uploads/2025/01/4145205164.png)

`Default Push Content` 是默认推送内容，`Clipboard` 是剪贴板中的内容，`Current page URL` 是当前打开网页的地址。

找到下面的 `New device push URL`：

![m67czgn6.png](/uploads/2025/01/3659401349.png)

填入前面获取的地址，https://bark.gugu.ovh/Xy4ssdd2pARjLfFY

{% note color:amber 多设备说明 如果有多台 iPhone，需要填写 `Alias`（别名）来区分不同手机。 %}

![m67czpxp.png](/uploads/2025/01/4147103659.png)

在网页上选取内容后，右键找到 **Push To Device**。

![m67czuzz.png](/uploads/2025/01/982685227.png)

手机端就会收到消息。

![m67czz67.png](/uploads/2025/01/410648858.png)

### Uptime Kuma 使用实例

安装教程：【好玩的 Docker 项目】搭建一个专属自己的网站监控——Uptime Kuma

进入设置：

![m67d067s.png](/uploads/2025/01/3979891738.png)

选择 Bark：

![m67fwhb2.png](/uploads/2025/01/3889809762.png)

接入点填写：

```text
https://域名/设备 ID
```

Bark 群组这边记得填写英文：

![m67fwq7a.png](/uploads/2025/01/2760850134.png)

如果填写中文，需要将它转换成浏览器可以识别的字符：

![m67fwwgg.png](/uploads/2025/01/3577293782.png)
![m67fx252.png](/uploads/2025/01/1703104589.png)

```text
%E7%BD%91%E7%AB%99%E7%8A%B6%E6%80%81%E9%80%9A%E7%9F%A5
```

否则会遇到 `Request path contains unescaped characters` 错误。

![m67fx9tq.png](/uploads/2025/01/2053764879.png)

测试成功，iPhone 上会收到这样的信息：

![m67fxjmh.png](/uploads/2025/01/1851917154.png)

### 更新 Bark

```bash
cd /root/data/docker_data/bark
docker-compose down
cp -r /root/data/docker_data/bark /root/data/docker_data/bark.archive  # 万事先备份，以防万一
docker-compose pull
docker-compose up -d
```

{% note color:amber 停止方式 不要使用 `docker-compose stop` 停止容器，因为需要额外时间等待容器停止；`docker-compose up -d` 在升级容器时会自动停止并立刻重建新容器，没有必要浪费这些时间。 %}

清理不再使用的 Docker 对象：

```bash
docker image prune
```

`prune` 用来删除不再使用的 Docker 对象，包括所有未被 tag 标记和未被容器使用的镜像。执行后会提示：

```text
WARNING! This will remove all dangling images.
Are you sure you want to continue? [y/N]
```

输入 `y` 确认。

利用 Docker 搭建的应用，更新非常容易。

### 卸载 Bark

```bash
cd /root/data/docker_data/bark
docker-compose down
cd ..
rm -rf /root/data/docker_data/bark  # 完全删除映射到本地的数据
```

可以卸载得很干净。

## 9. 常见问题

参考官方 FAQ：<https://bark.day.app/#/faq>。

## 10. 结语

祝大家用得开心，有问题可以去 GitHub 提 Issues，也可以在评论区互相交流探讨。

同时，有能力给项目做贡献的同学，也欢迎积极加入项目，贡献自己的一份力量。

最后，感谢开发人员们的辛苦付出，让我们能用到这么优秀的项目！

## 参考资料

- GitHub 官方仓库：<https://github.com/Finb/bark-server>
- 官方文档：<https://bark.day.app>
- 作者博客：<https://day.app/2018/06/bark-server-document/>
- V2EX 讨论：<https://www.v2ex.com/t/467407>
- Bark README：<https://github.com/Finb/Bark/blob/master/README.md>
