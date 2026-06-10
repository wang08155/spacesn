# AGENTS.md

## 项目概览
SpaceSniffer 官网 - 单页 HTML 静态网站，用于 SpaceSniffer 磁盘空间分析工具的下载引导和 SEO 推广。

## 技术栈
- 纯 HTML5 + CSS3 + 原生 JavaScript
- 无框架依赖，无构建步骤
- 模板：native-static（coze init）
- 字体：Noto Sans SC + Inter（Google Fonts .cn 域）

## 项目结构
```
/workspace/projects/
├── index.html          # 主页面（包含所有 CSS 和 JS）
├── styles/main.css     # 保留但样式已内联到 index.html
├── .coze               # 项目配置（native-static 模板）
├── DESIGN.md           # 设计规范
└── AGENTS.md           # 本文件
```

## 构建和运行命令
- 开发服务器：`python -m http.server 5000 --bind 0.0.0.0`（由 .coze 配置自动执行）
- 无构建步骤，修改 index.html 后刷新即生效

## SEO 要点
- 百度 SEO 优化：title/description/keywords 覆盖 SpaceSniffer 相关下拉词和相关搜索词
- 结构化数据：SoftwareApplication schema.org 标记
- 语义化 HTML 标签
- 关键词覆盖：SpaceSniffer下载、中文版、官网、磁盘空间分析工具、C盘清理、磁盘可视化等

## 下载链接
- 百度网盘：https://pan.baidu.com/s/1VU_bE4_REB9CucI_2CeZNg?pwd=8888
- 页面所有下载按钮均指向此链接，target="_blank" 跳转

## 代码风格指南
- 中文注释为主
- CSS 使用 BEM 思路但简化命名
- JS 不使用框架，原生 DOM 操作
- 响应式断点：900px / 600px
