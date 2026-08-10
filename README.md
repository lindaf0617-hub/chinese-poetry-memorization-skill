# Chinese Poetry Memorization Site Skill

一个面向 Codex 的开源 Skill，用于构建或维护统编版/人教版小学语文背诵网站。

它包含教材内容校准、逐句或逐段解释、教学主旨、横版意境图生成、蜡笔质感主页、低饱和学习页，以及背诵进度与重置验收流程。

## 安装

将 `build-chinese-poetry-memorization-site` 文件夹复制到 Codex 的个人 Skills 目录：

```text
~/.codex/skills/build-chinese-poetry-memorization-site
```

然后在任务中使用：

```text
Use $build-chinese-poetry-memorization-site to build a Chinese poetry memorization website.
```

## 仓库结构

- `build-chinese-poetry-memorization-site/SKILL.md`：核心工作流
- `references/`：教材内容、图片、排版、课程替换规范
- `assets/reference-implementation/`：单文件 MVP 参考实现和视觉样例

## 许可

MIT License。教材正文和生成图片的使用仍应遵守各自适用的版权与使用规则。
