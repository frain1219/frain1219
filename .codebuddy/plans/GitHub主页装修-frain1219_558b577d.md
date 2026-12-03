---
name: GitHub主页装修-frain1219
overview: 将 frain1219 的 GitHub Profile 仓库（README.md）从默认模板重写为「Claude 风」个性化主页：顶部数据统计+语言分布卡片、贪吃蛇动画、技术栈徽章墙，并通过 GitHub Actions 定时读取博客 RSS 自动更新最新文章列表。
design:
  architecture:
    framework: html
  styleKeywords:
    - Claude风
    - 暖色极简
    - 珊瑚橙点缀
    - 圆角卡片
    - 优雅克制动效
  fontSystem:
    fontFamily: PingFang SC
    heading:
      size: 24px
      weight: 600
    subheading:
      size: 18px
      weight: 500
    body:
      size: 16px
      weight: 400
  colorSystem:
    primary:
      - "#D97757"
      - "#C96442"
      - "#E8A087"
    background:
      - "#FAF7F2"
      - "#FFFFFF"
    text:
      - "#3D3929"
      - "#5A5548"
    functional:
      - "#D97757"
      - "#E8E1D5"
todos:
  - id: rewrite-readme
    content: 重写 README.md 为 Claude 风主页并加入统计卡片、蛇动画、徽章墙与博客占位区块
    status: completed
  - id: add-blog-workflow
    content: 新增 update-blog.yml 工作流定时读取 RSS 更新最新 5 篇博客列表
    status: completed
    dependencies:
      - rewrite-readme
  - id: add-snake-workflow
    content: 新增 snake.yml 工作流生成贪吃蛇 SVG 到 output 分支
    status: completed
    dependencies:
      - rewrite-readme
---

## 产品概览

将 frain1219 的 GitHub 主页（同名仓库 frain1219/frain1219 的 README）从默认模板升级为「Claude 风」个性化技术主页。整体采用暖米色基调与珊瑚橙点缀，顶部展示 GitHub 数据统计与语言分布卡片，中部加入贡献格子贪吃蛇动画，下方为技术栈徽章墙与自动更新的最新博客文章列表。

## 核心功能

- 顶部数据卡片：通过 github-readme-stats 展示代码提交量、Star 数、PR/Issue 数及常用语言分布
- 贪吃蛇动画：定时生成贡献热力格子上的贪吃蛇 SVG 并显示在主页
- 技术栈徽章墙：按「后端 / 硬件嵌入式 / 数据库 DevOps」分组展示 shields.io 徽章
- 博客联动：GitHub Actions 定时读取 frain1219.com 的 RSS 源，自动将最新 5 篇文章标题与链接写入 README 列表

## 技术栈选择

- 载体：GitHub 特殊仓库 README（Markdown + 有限 HTML）
- 统计卡片：anuraghazra/github-readme-stats，自定义 Claude 配色
- 贪吃蛇动画：Platane/snk GitHub Action，SVG 输出到 output 分支
- 博客联动：gautamkrishnar/blog-post-workflow GitHub Action（RSS 解析 + README 占位替换）
- 技术栈徽章：shields.io
- 自动化：GitHub Actions（cron 每日调度 + workflow_dispatch 手动触发）

## 实现方案

### 总体思路

重写 README，通过「外部 SVG 图片 + HTML 注释占位符」把数据卡片、蛇动画、徽章墙、博客列表四块内容组织起来；新增两个 GitHub Actions 工作流分别负责蛇动画生成与博客列表自动刷新。

### 关键决策

1. 博客联动采用成熟 Action `gautamkrishnar/blog-post-workflow`，而非手写解析脚本，复用其 RSS 解析、日期格式化、占位符替换与 git 提交能力，降低维护成本并规避边界情况。
2. 蛇动画采用 `Platane/snk` 生成 SVG 并推送到 `output` 分支，README 通过 raw.githubusercontent 链接引用，保证图片稳定可访问。
3. 全部视觉统一为 Claude 配色：背景 #FAF7F2、珊瑚橙 #D97757、暖灰文字 #3D3929、次要文字 #5A5548、边框 #E8E1D5。
4. 两个工作流均运行在 frain1219/frain1219 同一仓库，使用默认 GITHUB_TOKEN 即可完成写回，无需额外 PAT。

### 数据流

博客联动流程：

```mermaid
graph LR
  A[GitHub Actions 定时触发] --> B[blog-post-workflow]
  B --> C[读取 frain1219.com/rss.xml]
  C --> D[解析最新5篇标题链接日期]
  D --> E[替换 README 占位区块]
  E --> F[提交推送到 frain1219/frain1219]
```

蛇动画流程：

```mermaid
graph LR
  A[GitHub Actions 定时触发] --> B[Platane/snk]
  B --> C[读取贡献图生成 snake.svg]
  C --> D[推送到 output 分支]
  D --> E[README raw 链接引用]
```

## 实施细节

- README 中博客列表使用成对的 HTML 注释标记作为占位符（BLOG-POSTS:START 与 BLOG-POSTS:END），与工作流中 `comment_tag_name` 保持一致，避免出现无法替换的静态死区
- 蛇动画 SVG 输出文件名固定为 `github-snake.svg`，README 引用 `https://raw.githubusercontent.com/frain1219/frain1219/output/github-snake.svg`
- 博客工作流配置 `max_post_count: 5`、`feed_list: https://frain1219.com/rss.xml`，并设置 `permissions: contents: write`
- 蛇工作流使用 crazy-max/ghaction-github-pages 将生成目录推送到 output 分支，同样需要 contents 写权限
- 统计卡片使用 `show_icons=true`、`hide_border=true`，通过 `bg_color`、`title_color`、`text_color`、`icon_color` 定制 Claude 配色
- 徽章墙按三类分组，采用 for-the-badge 圆角风格、珊瑚橙底色与白色图标，并保留各技术官方 logo 以增强辨识度

## 目录结构

```
frain1219/
├── README.md                          # [MODIFY] Claude 风主页：问候语、双统计卡片、贪吃蛇动画引用、分组技术栈徽章墙、博客占位区块
└── .github/
    └── workflows/
        ├── update-blog.yml            # [NEW] 每日读取 RSS，更新 README 中最新 5 篇博客文章
        └── snake.yml                  # [NEW] 每日生成贡献格子贪吃蛇 SVG 到 output 分支
```

## 设计风格

采用 Claude 风暖色极简美学：以暖米/奶油白为底色，珊瑚橙 #D97757 作为贯穿性的强调色，暖灰 #3D3929 承载正文，营造优雅、克制且带极客气质的技术主页。

## 版式规划

- 顶部：居中问候语与个人标签，一句简短自我介绍（全栈开发 / 硬件折腾 / 生活随笔）
- 数据区：GitHub 统计卡片与语言分布卡片并排居中，圆角、去边框、珊瑚橙图标点缀
- 动效区：居中展示贡献格子贪吃蛇动画 SVG，作为页面的动态视觉焦点
- 徽章区：技术栈徽章墙按后端、硬件嵌入式、数据库 DevOps 三组排列，统一珊瑚橙主色
- 内容区：最新博客文章列表，展示文章标题、链接与日期，实现与博客的相互引流
- 整体留白充足，信息层级清晰，卡片圆角柔和，交互上以静态优雅为主、蛇动画单点聚焦