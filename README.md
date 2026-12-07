# AI 音乐 MV 创作原型 · 静态网页版

这个 Freebeat 风格的交互原型演示如何把一首歌变成一份 MV 创作方案。选定演唱、叙事或自动风格，再选音乐、填写画面描述，就能体验从参数校验到进度反馈的过程。生成进度和完成提示由浏览器模拟。[打开在线演示](https://1229-ai-music-mv-demo.netlify.app/)

![初版首页中的 SINGING、STORYTELLING、AUTOMATIC 三张风格卡片](docs/screenshots/style-selection.jpg)

## 本地运行

在仓库根目录用 Python 3 启动静态文件服务，然后打开 `http://127.0.0.1:8000/`。

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

## 走一遍创作流程

1. 在 `index.html` 点击风格卡片，在弹窗里选择「确认进入音乐页面」。
2. 在 `music.html` 选曲，也可以点击 `Skip` 先看下一页。创作页会提示补齐缺少的参数。
3. 在 `create.html` 核对风格和配乐、填写画面描述，点击 `Create` 查看模拟进度和完成弹窗。点击风格或音乐标签可返回修改选择。

页面用原生 HTML、CSS 和 JavaScript 实现，使用 `localStorage` 在页面间保留所选风格、音乐与创作描述。原型还包含独立的 `edit.html` 编辑界面。

[同一作品的 React 交互版本](https://github.com/Tully-L/1231-Freebeat-demo)
