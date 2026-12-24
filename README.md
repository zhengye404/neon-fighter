# 霓虹战机 · 微信 H5 入口版

这是**原版霓虹战机**的 Web 版，不是新游戏，也不是 Lite 版。

玩法、数值、画面和桌面版保持一致，只是把入口做成了带图标的手机页面，方便在微信里点开直接玩。

## 文件

- `index.html`：带游戏图标的首页
- `game.html`：原版游戏本体
- `icon.png`：首页 / 分享图标
- `favicon.png`：浏览器标签图标
- `neon-fighter-web.tar.gz`：游戏资源包

## 部署

把本文件夹内所有文件原样上传到任意 HTTPS 静态托管，例如：

- GitHub Pages
- Cloudflare Pages
- 自己的服务器

分享链接使用：

```text
https://你的域名/index.html
```

## 本机测试

在文件夹内运行：

```powershell
python -m http.server 8000
```

然后访问：

```text
http://127.0.0.1:8000/index.html
```

## 说明

- 这是 H5 网页版，微信内点开即可玩。
- 首页会显示游戏图标和标题。
- 游戏本体就是原版霓虹战机，不是另一个游戏。
