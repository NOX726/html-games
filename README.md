# HTML 游戏合集

个人 HTML 游戏作品集，纯前端单文件实现，打开即玩，无需构建或联网。

## 在线体验

开启 GitHub Pages 后可通过仓库主页访问（Settings → Pages → Deploy from a branch → `main` / root）。

## 游戏列表

| 游戏 | 文件 | 说明 |
|---|---|---|
| 扫雷 · Minesweeper | [minesweeper.html](minesweeper.html) | 初/中/高级与自定义棋盘、首点保护、BFS 空白展开、数字 chord 快速展开、九宫格提示线、明暗主题、Web Audio 合成音效、最佳成绩本地记录 |

## 本地运行

直接双击 `index.html` 打开游戏大厅，或用任意静态服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 添加新游戏

1. 把新的单文件游戏（如 `snake.html`）放到仓库根目录
2. 在 `index.html` 的 `.grid` 中新增一张卡片，链接指向该文件，并把「已收录」数量 +1
3. 在本 README 的表格中补一行

## 版权说明

本仓库代码与素材版权归作者所有，仅作作品展示，未附加开源许可证；如需商业授权请联系作者。
