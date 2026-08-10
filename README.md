# 古诗文背诵网站 Skill

把统编版/人教版小学语文内容，做成孩子能看懂、能记住、能检查进度的背诵网站。

## 能做什么

- 校准教材原文，拆分逐句或逐段记忆块
- 生成重点字词、白话句意和教学主旨
- 按意境选择水墨画或国风场景图，并保持横版构图
- 生成蜡笔质感主页与低饱和学习页
- 支持隐藏文字、错句标记、家长抽查、掌握进度和整篇重置

## 功能示例

### 网站首页

鲜亮的蜡笔手账风格，让孩子快速选择年级、课程并查看整册进度。

![网站首页](docs/images/homepage.png)

### 诗词学习页

低饱和、冷静的学习界面，把原文、重点字词、句意和背诵练习放在同一条学习路径中。

![诗词学习页](docs/images/poetry-page.png)

### 国风水彩意境图

根据诗句意境选择水墨画或国风场景图，并统一采用适合网页展示的横版构图。

![国风水彩意境图](docs/images/guofeng-watercolor.png)

## 安装与使用

### Codex

将 `build-chinese-poetry-memorization-site` 复制到 Codex Skills 目录：

```text
~/.codex/skills/build-chinese-poetry-memorization-site
```

```text
Use $build-chinese-poetry-memorization-site to build a Chinese poetry memorization website.
```

### Claude Code

将 `build-chinese-poetry-memorization-site` 复制到 Claude Code 的个人 Skills 目录：

```text
~/.claude/skills/build-chinese-poetry-memorization-site
```

在 Claude Code 中直接调用：

```text
/build-chinese-poetry-memorization-site
```

也可以直接用自然语言描述要制作或修改的古诗文背诵网站，Claude Code 会在相关任务中自动发现这个 Skill。

## 许可

[MIT License](LICENSE)。教材正文与生成图片仍应遵守各自适用的版权及使用规则。
