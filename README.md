<p align="center">
  <img src="cover.png" alt="HTML 游戏合集 · HTML Games 封面" width="100%">
</p>

# HTML 游戏合集

简体中文 | [English](README_EN.md)

个人 HTML 游戏作品集，纯前端单文件实现，打开即玩，无需构建、安装或联网。

## 在线体验

已开启 GitHub Pages：https://nox726.github.io/html-games/

| 页面 | 语言 | 链接 |
|---|---|---|
| 游戏大厅 | 简体中文 | [index.html](index.html) |
| 游戏大厅 | English | [index_en.html](index_en.html) |
| 扫雷 | 简体中文 | [minesweeper.html](minesweeper.html) |
| 扫雷 | English | [minesweeper_en.html](minesweeper_en.html) |

各页面右上角均有 **EN / 中文** 按钮可一键切换语言。

## 微信分享给家人

已针对微信内置浏览器（含旧版 X5 / Android WebView）做兼容适配，直接把**在线链接**发到微信聊天即可点开游玩：

- 扫雷直达：https://nox726.github.io/html-games/minesweeper.html
- 游戏大厅：https://nox726.github.io/html-games/

> 注意：请发**链接**，不要把 `.html` 文件当附件发送——微信里点开 HTML 附件通常无法正常渲染页面。若微信提示「在浏览器打开」或加载异常，点右上角 **「···」→「在浏览器打开」** 即可。

手机玩法：点格子翻开，长按格子插旗，点数字可显示九宫格提示线或快速展开；中级 / 高级棋盘可左右滑动。

## 游戏列表

| 游戏 | 中文版 / 英文版 | 说明 |
|---|---|---|
| 扫雷 · Minesweeper | [minesweeper.html](minesweeper.html) / [minesweeper_en.html](minesweeper_en.html) | 初/中/高级与自定义棋盘、首点保护、BFS 空白展开、数字 chord 快速展开、九宫格提示线、明暗主题、Web Audio 合成音效、最佳成绩本地记录 |

## 本地运行

直接双击 `index.html`（中文）或 `index_en.html`（英文）打开游戏大厅，或用任意静态服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 添加新游戏

1. 把新的单文件游戏（如 `snake.html`）放到仓库根目录
2. 在 `index.html` 和 `index_en.html` 中各新增一张卡片，并把「已收录」数量 +1
3. 在 `README.md` 和 `README_EN.md` 的表格中补一行

## 版权说明

本仓库代码与素材版权归作者所有，仅作作品展示，未附加开源许可证；未经许可请勿用于商业分发。
