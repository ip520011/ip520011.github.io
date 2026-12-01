# Laoyang's Blog

使用 Hexo 8 和 Stellar 2 构建的个人博客。

## 本地运行

```sh
npm install
npm run doctor
npm run server
```

浏览器访问 <http://localhost:4000>。

## 构建

```sh
npm run clean
npm run build
```

生成结果位于 `public/`。

## 发布

推送到 `main` 分支后，GitHub Actions 会构建并发布到 GitHub Pages。
