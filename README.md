# QR Image Site

一个极简静态网页，用来放一张图片并生成二维码分享。

## 替换图片

1. 把你的图片放到 `assets` 文件夹里，比如 `poster.jpg`。
2. 打开 `index.html`，把这一行里的路径改成你的图片：

```html
<img class="main-image" src="./assets/poster.jpg" alt="扫码查看图片">
```

## 发布

这个项目是纯静态网页，可以直接发布到 GitHub Pages、Netlify、Vercel，或任意支持静态网站的服务器。

发布后拿到网址，再用二维码工具把网址生成二维码即可。
