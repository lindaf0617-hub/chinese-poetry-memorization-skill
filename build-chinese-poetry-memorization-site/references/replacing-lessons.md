# Replacing lessons

Treat lesson replacement as a data, asset, state, and curriculum change—not a title edit.

## Checklist

1. Verify the new text against an official textbook or authoritative education source.
2. State any grade or semester mismatch. If the user intentionally builds a custom group, keep the requested placement but change misleading labels such as “文言文” or exact semester totals.
3. Give every replacement a new stable `id`. Never reuse the removed lesson ID, because saved mastery would transfer incorrectly.
4. Replace the lesson object, `insights[id]`, `themes[id]`, image prefix, prompt-manifest entries, grade metadata, README totals, and ZIP together.
5. Split long prose into teachable paragraphs or reasoning steps. Require one explanation and one horizontal image per block.
6. Let stale local-storage keys remain harmless unless a migration is explicitly needed; grade progress must count visible lesson IDs only.
7. Confirm the new lesson starts unmastered even when the removed lesson was mastered.
8. Remove old project images only after code and prompt searches show no remaining references. Keep generated-cache originals intact.
9. Test all practice modes and `mark mastered → reset → home`. Verify the grade count drops by exactly one after reset.
10. Rebuild the distributable ZIP and inspect its entries for new assets and removed IDs.

## Worked replacement shape

The bundled implementation replaces two four-block lessons with two five-block narrative lessons. It uses:

- `liangxiao_1.png` … `liangxiao_5.png`
- `caochong_1.png` … `caochong_5.png`
- `文言文` for `两小儿辩日`
- `课文` for `曹冲称象`

Use this structure as a workflow example. Recheck exact text and target scope for every new project.
