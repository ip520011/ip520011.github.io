---
title: "教你申请永久免费的 us.kg 域名 支持接入 Cloudflare"
date: 2024-06-18 11:23:00
updated: 2024-09-13 09:46:16
cover: "/images/covers/cloudflare.webp"
categories:
  - "linux"
tags:
  - "cloudflare"
  - "us.kg"
---

# 前言

之前的永久免费域名 eu.org 已经很久没有审批新的域名了，今天给大家推荐的 us.kg 不需要审批，注册账号申请域名后直接可以使用，并且它也可以像 eu.org 一样接入 Cloudflare

在申请之前需要注意以下几点：

- 每个账号可以注册 3 个域名
- 永久免费，但每年需要提前 180 天手动续期 1 次
- 注册时需要 KYC，但目前没有验证，可以随意填写
- 免费域名不能保证长期稳定，请勿用于生产环境

# 申请步骤

1. 打开申请页面(https://register.us.kg/)，点击下方的 Sign up
![image.png][1]

2. 填写相关信息，注意邮箱不可以使用临时邮箱，其余信息可以使用这个工具生成
![image.png][2]

3. 登录后可能需要 KYC ，内容可以任意填写，图片也可以随意上传一张，系统会自动通过审核
4. 完成 KYC 进入后台后，可以直接点击左侧的 Domain Registration 申请域名
![image.png][3]

5. 填写 NS，将 Cloudflare 的 NS 填入即可
![image.png][4]

6. 完成以上步骤后，就能看到域名申请成功了
![image.png][5]

7. 等待片刻之后，会收到 Cloudflare 邮件，提示域名成功接入，此时就可以直接在 Cloudflare 解析使用域名了
![image.png][6]


  [1]: /uploads/2024/06/283332883.png
  [2]: /uploads/2024/06/2722014573.png
  [3]: /uploads/2024/06/3071701572.png
  [4]: /uploads/2024/06/801067328.png
  [5]: /uploads/2024/06/172082700.png
  [6]: /uploads/2024/06/2741417439.png
