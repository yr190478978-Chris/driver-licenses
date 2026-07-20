# 科一四提分助手 ⭐

> 纯前端 · 零依赖 · 免费使用 · 双击即用的科目一/科目四速记工具
>
> 觉得有用？右上角点个 Star ⭐

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 是什么

一个单文件 HTML （`index.html`），打开就能用：

- 📚 **知识点总览** — 红字标考点 · 口诀助记 · 例题对照
- ✏️ **组题刷题** — 随机/章节/题型/自定义题数
- 📝 **模拟考** — 自动判分 · 错题回顾
- 🔁 **24 组易混淆对比** — 标志 · 手势 · 记分 · 处罚 · 急救……
- 👤 **错题本 + 薄弱点统计** — 知道哪里不会，不用盲目刷题

## 直接使用

1. 下载 `index.html`
2. 双击打开（手机/电脑都能用，推荐 Chrome）

或者用 GitHub Pages 一键部署（见下方）。

## 用 GitHub Pages 部署（免费）

1. Fork 本仓库
2. Settings → Pages → Source 选 `main` 分支 → Save
3. 等一分钟，打开 `https://你的用户名.github.io/科一四提分助手/`

## 本地开发

```
jiakao/
├── index.html      # 单文件入口
├── styles.css      # CSS
├── app.js          # 核心逻辑
├── data/
│   ├── k1.js       # 科目一题库
│   ├── k4.js       # 科目四题库
│   └── confuse.js  # 易混淆对比
└── README.md
```

修改 `data/` 下的题库或 `app.js` 的逻辑后，用以下命令重新打包为单文件：

```bash
cat styles.css data/k1.js data/k4.js data/confuse.js app.js > all.js
# 手动复制 HTML 头部 + <script> 包裹
```

或直接改 `index.html` 内联版本（数据都在 Script 标签里）。

## 贡献

欢迎 PR。特别需要：
- 题库补充 / 校对
- 易混淆对比扩展
- UI 优化
- 科目二/三扩展

## 免责

内容整理自官方知识点，仅供学习参考，请以官方教材和考场为准。

## License

个人学习使用免费。商用需联系授权。

© Chris · 2026
