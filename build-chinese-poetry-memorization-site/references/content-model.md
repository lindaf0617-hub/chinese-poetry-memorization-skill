# Content model

## Lesson schema

Represent each work with:

```js
{
  id, grade, type, title, author, prose,
  lines: ["one meaningful memory block", "next block"]
}
```

For every `lines[i]`, create:

```js
{
  words: ["词：教材义", "词：教材义"],
  meaning: "准确、完整、适合本年级的白话句意。",
  scene: "能帮助孩子回忆先后、动作或对比的画面提示。"
}
```

For the whole work, create:

```js
{
  scene: "按正文顺序串起全部画面的脉络。",
  meaning: "教材式主旨大意。"
}
```

## Writing rules

- Use textbook annotations first; allow a second accepted gloss only when it does not change the expected school answer.
- Explain ancient place names, official terms, allusions, interchangeable characters, and unusual pronunciations.
- Translate the whole syntax. Do not merely replace individual words.
- Keep the memory cue visual and sequential; do not repeat the modern translation.
- Use `诗人通过……描写……表达……` for poems, `词人通过……` for ci, and `文章通过……故事/论述……说明/赞颂……` for prose.
- Preserve emotional precision: distinguish 羁旅愁思, 思乡, 爱国, 讽刺, 喜悦, 闲适, 知音之情, and practical moral lessons.
- If an interpretation is debated, choose the version explicitly supported by the target textbook or mainstream primary-school teaching design.

## Scope checklist

- Edition and publication year
- Grade and semester
- Main lessons only or also `日积月累`
- Required full recitation versus selected paragraphs
- Current textbook character forms
- Lesson count, poem/prose count, block count, and corresponding image count
