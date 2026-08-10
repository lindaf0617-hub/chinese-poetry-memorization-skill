# Layout and interaction system

## Homepage

- Put the grade/semester selector above the hero.
- Keep each grade's progress independent.
- Use a vivid, tactile hand-drawn homepage: wax-crayon texture, warm paper, bold black outlines, bright but harmonious orange/yellow/blue/green accents.
- Default design tokens: ink `#211f1a`, warm paper `#fff8df`, orange `#ff7a2f`, yellow `#ffd84d`, blue `#67d8e6`, green `#9bd552`, pink `#ff9fbd`.
- Use irregular hand-drawn radii, `3px` dark outlines, hard offset shadows of roughly `4–8px`, and very slight card rotations. Keep the effect tactile, not messy.
- Rotate lesson-card backgrounds through the bright accent family instead of assigning one dominant color to every card.
- Make the hero horizontal. Reserve negative space for the current lesson title and CTA.
- Place the crayon hero illustration on the right and copy on the left. A desktop hero around `410px` high, with a cream translucent text patch and hard dark shadow, matches the bundled reference.
- Show one completion ring and a grid of lesson cards. Each card contains index, type, title, author, completion mark, and mini progress.
- On mobile, keep the illustration horizontal and let the hero grow vertically; do not crop it into portrait imagery.

## Study page

- Use low-saturation cool palettes: mist blue, gray green, blue gray, muted violet gray, warm gray paper.
- Keep controls secondary to the illustration and text.
- Order content as: image → original sentence → listen button → key words → modern meaning → visual memory cue.
- Display images full-width at `aspect-ratio:16/10; object-fit:cover`.
- Stack explanation columns on narrow screens.
- End with a whole-work card containing both `画面脉络` and `主旨大意`.

## Practice modes

1. 图解句意
2. 完整读
3. 隐去 30%
4. 隐去 60%
5. 独立背

Support natural browser speech, optional speech recognition, weak-line marking, parent random check, and explicit mastery confirmation. Do not let answering easy prompts automatically mark a work mastered.

## State semantics

Store at least:

```js
{ mastered:false, weak:[], reviews:0, lastReview:null }
```

- Overall grade progress counts mastered works only.
- Mini card progress can reflect review count until mastered.
- Grade switches must not mix totals.
- `重置本篇` must replace the entire lesson state with the default object, clear result UI and weak-only mode, update the badge, call the home update, and show a clear confirmation.
- Verify reset through visible UI: `1 / N → 0 / N`, ring `>0% → 0%`, mini progress `100%/75% → 0%` when no other works are mastered.

## Browser QA

- Open every lesson and compare sentence count with image count.
- Check missing images and console errors.
- Test grade persistence and independent totals.
- Test all five practice modes and return navigation.
- Test desktop and mobile breakpoints for horizontal overflow.
- Test `mark mastered → reset → home` end to end.
