# IdiomMaster · 习语达人

> 面向英语专业学生（专四 / 专八备考）的习语学习 Web 应用。地道英语的「密码本」——弄懂习语，才真正读懂英语。

## 项目简介

习语、短语动词与固定搭配是专四专八的常考内容，也是英语学习者理解地道英语的难点。IdiomMaster 收录 37 条高频习语与搭配，每条提供来源故事、真实对话语境、中文释义与使用提示，让学习从「记住」变成「理解并会用」。

## 功能介绍

- **每日一习语**：根据日期自动更新，每天推送一条习语，养成积累习惯。
- **分类浏览**：按「习语 / 短语动词 / 固定搭配」三类筛选，共 37 条词条。
- **词条详情**：每条含英文释义、中文含义、词源小故事、真实对话例句（含翻译）与使用提示。
- **快速检索**：支持按习语、中文或英文释义搜索。
- **收藏夹**：点亮星标收藏喜欢的习语，本地持久化保存。
- **发音朗读**：调用浏览器语音合成朗读习语。
- **习语闯关**：看习语选含义，8 题一组，即时反馈、错题解析与计分。

## 技术栈

纯前端实现，无后端依赖：`HTML5` + `CSS3` + 原生 `JavaScript`。数据以 JS 对象内置于页面，收藏使用 `localStorage` 存储。

## 运行说明

### 方式一：直接打开

双击 `index.html`，用任意现代浏览器（Chrome / Edge / Firefox）打开即可使用。

### 方式二：本地服务器（推荐）

```bash
# Python
python -m http.server 8000
# 或 Node.js
npx serve .
```

浏览器访问 `http://localhost:8000`。

### 部署到 GitHub Pages

1. 将本目录推送到 GitHub 仓库。
2. 进入仓库 Settings → Pages → Source 选择 `main` 分支 / root 目录。
3. 保存后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

## 在线演示

- GitHub Pages 网址：https://bruce-li-cell.github.io/idiommaster/
- GitHub 仓库：https://github.com/Bruce-Li-cell/idiommaster
- WorkBuddy 在线链接：https://idiommaster-hub.app.workbuddy.host/?sharecode=DKSGBOFMQ2

## 目录结构

```
idiommaster/
├── index.html   # 应用主体（结构 + 样式 + 逻辑 + 习语数据）
├── README.md    # 项目说明
└── LICENSE      # MIT 开源许可
```

## License

MIT © 2026
