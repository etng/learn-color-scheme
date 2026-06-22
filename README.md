# 配色工作台

这是一个纯静态的配色学习与验证工具集合。页面不依赖后端服务，直接打开 HTML 文件即可使用，也可以通过 GitHub Pages 在线访问。

## 在线入口

- 主页索引：`https://etng.github.io/learn-color-scheme/`
- 推荐版本：`https://etng.github.io/learn-color-scheme/color-workbench.html`
- 经典版本：`https://etng.github.io/learn-color-scheme/color-workbench-classic.html`

## 页面说明

| 页面 | 用途 |
| --- | --- |
| `color-workbench.html` | 推荐入口。包含颜色角色面板、多模板预览、局部判断、60-30-10 检查、CSS 变量和常见框架主题导出。 |
| `color-workbench-classic.html` | 早期版本。保留单页官网预览和基础 CSS 变量导出，适合快速对照。 |

## 本地使用

直接用浏览器打开 `index.html`，再从索引页进入对应工具。也可以直接打开任意一个工作台 HTML。

如果需要用本地服务预览：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 发布

本仓库使用 GitHub Pages 从 `main` 分支根目录发布静态页面。推送到 `main` 后，GitHub Pages 会自动更新线上页面。
