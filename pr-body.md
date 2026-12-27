## Summary

The close button in `Dialog` was exactly as big as its 16 px icon, so on a phone a tap that landed next to it did nothing.

The button now has 12 px of padding with a matching negative margin on the top, bottom and right. That makes it 40 x 40 px while the icon stays where it was and the header keeps its height. The focus ring is drawn inside the button, because at the normal 2 px offset the panel's `overflow-hidden` would cut off its top edge.

The change is not limited to phones. Nothing moves on desktop either, and the larger target helps there too.

Measured in Chrome at 360 px and 1280 px wide:

| | Before | After |
| --- | --- | --- |
| Close button | 16 x 16 | 40 x 40 |
| Icon | 16 x 16, same position | 16 x 16, same position |
| Header height | 45 px | 45 px |

One thing to know: the button takes 12 px more on its left, so a very long title wraps 12 px sooner.

![Close button tap area before and after at 360 px wide](https://raw.githubusercontent.com/shreyanshverma7/redcell/5a218494ed722eab3b38adbf3281889a34beabc9/dialog-close-tap-area.png)

The screenshot is the `Dialog` component with sample fields at 360 px wide, not a full page of the app. The green box marks the area that takes a tap.

## Related issue

Closes #766

## Type of change

- [x] Bug fix
- [ ] New feature
- [ ] Refactor or cleanup
- [ ] Docs
- [ ] Other

## Checklist

- [ ] `uv run pytest` passes
- [x] `bun run typecheck` and `bun run build` pass
- [x] No em-dashes, smart quotes, or AI-sounding copy in code, UI, docs, or commit messages
- [x] The change is focused on a single thing
- [x] UI changes include a screenshot
- [x] Anything security-sensitive was handled per SECURITY.md, not in a public PR

I did not run `uv run pytest` because the change is one line of class names in the web app. `bun vitest run` (894 tests) and `bun run lint` pass as well.
