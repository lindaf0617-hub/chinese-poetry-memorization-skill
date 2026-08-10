# Image style and generation

## Choose style from the text

| Text signal | Preferred style | Visual priority |
|---|---|---|
| 山水、月夜、清泉、烟雨、江河、季节、空寂、幽静 | 水墨设色画 | Environment, atmosphere, spatial depth |
| 人物行动、历史事件、对话、临终嘱托、行军、故事道理 | 国风场景图 | Character, action, historical setting |
| 景物承载人物情感，如夜泊、思乡、送别 | Hybrid: water-ink landscape with restrained narrative figure | Landscape first, figure as memory anchor |
| 抽象比喻、理想与象征 | Symbolic Chinese-style scene | One coherent metaphor, not a collage of unrelated icons |

Do not select style by genre alone. A 文言文 can need a quiet water-ink scholarly scene; a poem can need a concrete historical narrative scene.

## Shared visual baseline

- Landscape `16:10` display ratio.
- Refined Chinese ink with restrained mineral color on textured xuan paper.
- Low saturation, cinematic depth, poetic realism; child-friendly but not cartoonish.
- One strong memory focus per image.
- Historically plausible architecture, clothing, tools, geography, time of day, and weather.
- No poem text, pseudo-calligraphy, subtitles, labels, seals, borders, watermark, or modern objects.
- Avoid glossy 3D, photorealistic cosplay, generic fantasy, busy montage, and decorative elements that do not help recall.

## Prompt recipe

```text
Use case: historical-scene
Asset type: horizontal 16:10 memory illustration for a Chinese elementary-school poetry learning page
Primary request: Illustrate the meaning of “<exact sentence>”.
Scene: <literal scene, central action, emotion, and one memory anchor>.
Style/medium: <water-ink landscape / Chinese historical narrative scene / restrained hybrid>, refined ink-and-mineral-color painting on textured xuan paper, cinematic depth, poetic realism, suitable for children but not cartoonish.
Composition/framing: horizontal; <foreground/midground/background>; one clear focal point.
Lighting/mood: <time, weather, emotion>.
Color palette: low-saturation <specific cool/warm palette>.
Constraints: historically plausible; no readable text, calligraphy, seals, border, watermark, or modern objects.
```

## Generation workflow

1. Build a filename manifest before generation: `<lesson-id>_1.png`, `<lesson-id>_2.png`, etc.
2. Write one scene prompt per memory block; never use one batch prompt to create unrelated scenes.
3. Use the built-in image generation tool for each image.
4. Inspect outputs individually. Confirm sentence accuracy before aesthetic preference.
5. Copy final images into `assets/scenes/` and leave generated-cache originals intact.
6. Save the prompt manifest as `assets/scenes/PROMPTS.md` or equivalent.
7. Test every `<img>` path in the real page.

## Narrative lesson pattern

For dialogue and problem-solving texts such as `两小儿辩日` or `曹冲称象`:

- Keep the same main characters, clothing palette, age, and historical period across every scene.
- Give each block one visible reasoning anchor: opposing gestures, apparent sun size, cool-versus-hot sensation, an impractical giant scale, a waterline, or weighed stones.
- Prefer one decisive moment over a multi-panel collage. A nearby prop may foreshadow the next step only when it clarifies the method.
- For a process, show the physical equivalence that makes the method memorable. In `曹冲称象`, the waterline is more important than decorative officials or architecture.
- Avoid turning metaphor or observation into a misleading scientific diagram.

## Accuracy checks

- Does the moon position match `月出`, `月落`, or `日暮`?
- Does weather match rain, snow, frost, wind, mist, or clear sky?
- Are action direction and sequence correct: arriving versus leaving, ascending versus descending, returning versus departing?
- Are the right people present, and are invented figures avoided?
- Does a metaphor remain understandable without becoming a literal factual error?
- Is the most important memory anchor visible at normal card size?

## Reference assets

- `assets/reference-implementation/sample-water-ink.png` demonstrates landscape-led imagery.
- `assets/reference-implementation/sample-guofeng-scene.png` demonstrates character-led historical narrative.

Use these as quality anchors, not as edit targets or identity references.
