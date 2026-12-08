# Collection · 常用网站导航页

> 一个纯静态的「常用网站」收藏页，把常用的学习 / 教务 / 考试站点集中到一页。

## 简介

`index.html` 里手写了一组常用链接（教务系统、中国知网、四六级官网、计算机等级考试、菜鸟教程等），
并用 jQuery 在文档加载完成后给页面上所有 `<a>` 标签统一加上 `target="_blank"`，
点击任意链接都会在新标签页打开。

## 实现要点

- 纯 HTML + 内联 `<style>`，没有构建步骤，也不依赖本地服务
- 链接的四种状态（未访问 / 已访问 / 悬停 / 按下）分别配色
- 通过 CDN 引入 jQuery 3.6.0（`https://cdn.staticfile.org/...`），离线环境下样式仍在、自动新窗口打开会失效
- 部分链接指向 `*.zust.edu.cn` 的图书馆代理入口，校外访问通常需要学校 VPN

## 如何运行

直接用浏览器打开 `index.html` 即可。

想在手机上或其它设备访问时，用任意静态服务器（Python 标准库即可，无需安装依赖）：

```bash
python3 -m http.server 8000
# 然后浏览器访问 http://localhost:8000/
```

Windows 上把 `python3` 换成 `py -3` 或 `python` 即可。

## 项目结构

```text
Collection/
├── index.html   # 页面全部内容（样式内联，无外部文件）
├── .replit      # Replit 运行配置（静态站点 + HTML/CSS/JS 语言服务）
└── replit.nix   # Replit 的 Nix 依赖声明
```

## 说明

- 字体指定了 `方正粗黑宋简体`，未安装该字体的系统会自动回退到默认中文字体
- 部分 `href` 前面多了一个空格（例如 `href=" https://..."`），浏览器一般能自动修正，但建议顺手清掉
- 链接列表属于个人使用习惯，增删直接编辑 `index.html` 的 `<body>` 即可

## 相关链接

- GitHub 仓库：<https://github.com/MeltYouDown/Collection>

## 许可证

本项目使用 [MIT 许可证](./LICENSE)。
