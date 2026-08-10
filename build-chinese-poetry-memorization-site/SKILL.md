---
name: build-chinese-poetry-memorization-site
description: Build, extend, or revise Chinese elementary-school poetry, classical-prose, and narrative-text memorization websites aligned with 统编版/人教版教材. Use when Codex needs to research textbook texts, replace lessons, create per-line explanations and teaching-standard themes, generate matching 水墨画 or 国风场景图, preserve a vivid crayon homepage with calm study pages, or add recitation, hiding, weak-line, speech, parent-check, mastery, progress, and reset behavior to a local HTML learning app.
---

# Build Chinese Poetry Memorization Site

Create a small, child-usable memorization product rather than a general content portal. Preserve textbook accuracy, make every sentence understandable, and use imagery only when it strengthens recall.

## Workflow

1. Confirm the exact textbook edition, grade, semester, and scope.
   - Prefer the official electronic textbook or an authoritative education source.
   - Distinguish lesson texts from `日积月累`; include the latter only when requested or when the existing product already does.
   - Record sources used. Do not guess disputed wording, character forms, pronunciation, or lesson membership.
2. Build the lesson data before changing UI.
   - Split poems by couplet or meaningful sentence.
   - Split long classical prose by teachable paragraph or memory block, not arbitrary length.
   - For each block provide `words`, accurate modern meaning, and a visual memory cue.
   - Add a whole-work scene sequence and a teaching-standard main idea using “通过……的描写，表达了……” or “文章通过……说明/赞颂……”.
   - Read [references/content-model.md](references/content-model.md) when creating or auditing lesson content.
   - When replacing or removing lessons, read [references/replacing-lessons.md](references/replacing-lessons.md) and update data, state IDs, images, labels, prompt manifests, and totals as one atomic change.
3. Choose the image mode from meaning, not from a fixed global style.
   - Use **水墨设色画** for landscape, moonlight, mist, seasons, quiet lyricism, natural movement, and environment-led imagery.
   - Use **国风场景图** for people, historical events, narrative action, dialogue, moral stories, patriotic scenes, or concrete memory actions.
   - Use a restrained hybrid only when landscape and narrative carry equal weight.
   - Read [references/image-and-prompting.md](references/image-and-prompting.md) completely before generating images.
4. Generate one horizontal image per memory block.
   - Use the built-in image generation tool; issue one call per distinct scene.
   - Generate at landscape orientation and display at `16:10`; keep one strong memory focus.
   - Inspect every result for textual accuracy, historical plausibility, composition, accidental text, and scene-to-line mapping.
   - Save final assets inside the project; never leave project references pointing only to generated-image cache paths.
5. Implement or extend the site.
   - Prefer the existing project structure. For a new one-file MVP, copy `assets/reference-implementation/index.html` as a starting point and replace its lesson data and image references.
   - Preserve the homepage's lively hand-drawn character while keeping study pages calm and low-saturation so illustrations remain dominant.
   - Read [references/layout-and-interactions.md](references/layout-and-interactions.md) before designing or changing UI behavior.
   - Do not apply unrelated personal design systems unless the user explicitly requests one.
   - Treat `assets/reference-implementation/index.html` as a worked implementation, not as a source of textbook truth. Revalidate its lesson scope whenever reusing it.
6. Validate the real learning flow in a browser.
   - Check every grade, lesson, sentence count, image path, whole-work summary, and mode.
   - Test `mark mastered → reset lesson → return home`; mastery count, overall ring, card progress, weak lines, reviews, and last-review state must all return to zero for that lesson.
   - Check desktop and narrow-screen overflow, missing images, console errors, natural reading order, and button labels.
7. Deliver the runnable folder and a ZIP. Report added lessons, image count, sources, and the final prompt set or its saved path.

## Non-negotiable quality rules

- Use exact textbook text. Never silently modernize, simplify, or substitute a familiar variant.
- Keep explanations suitable for the target grade but academically accurate.
- Treat ambiguous literary interpretations conservatively; do not force a disputed advanced interpretation into elementary-school content.
- Never put readable poem text inside generated images.
- Avoid generic “ancient China” wallpaper. Every image must encode the sentence's key action, contrast, emotion, or spatial relationship.
- Keep images horizontal even on mobile; stack text below the image instead of turning images into portrait crops.
- Keep grade progress independent and local. Reset must clear the entire lesson state.

## Bundled resources

- `references/content-model.md`: lesson schema and textbook-writing rules.
- `references/image-and-prompting.md`: water-ink versus narrative-style decision matrix, prompt recipe, and validation rules.
- `references/layout-and-interactions.md`: visual hierarchy, responsive layout, modes, and progress semantics.
- `references/replacing-lessons.md`: safe lesson replacement, progress-state, asset-cleanup, and curriculum-label checklist.
- `assets/reference-implementation/index.html`: proven single-file MVP implementation.
- `assets/reference-implementation/PROMPTS.md`: full prompt manifest from the worked implementation.
- `assets/reference-implementation/home-hero-crayon.png`: optional vivid homepage hero reference.
- `assets/reference-implementation/sample-water-ink.png`: water-ink scene reference.
- `assets/reference-implementation/sample-guofeng-scene.png`: narrative Chinese-style scene reference.
