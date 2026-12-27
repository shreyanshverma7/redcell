## Summary

On the phone layout a toast sat on top of the bottom bar and took the taps meant for it. `Toaster` was fixed at `bottom-4` and did not account for the bar.

On phones it now sits above the bar: the bar height (`--rc-bottom-nav-h`) plus the bottom safe area (`--rc-safe-bottom`) plus a 12px gap. It uses the existing `phone` variant, so the desktop position stays `bottom-4 right-4`. Because `--rc-bottom-nav-h` drops to 40px in short landscape, the same rule covers both orientations.

Measured in Chrome with phone emulation, toast bottom edge against the top of the bar:

| Viewport | Bar top | Toast bottom before | Toast bottom after |
| --- | --- | --- | --- |
| 360 x 740 | 684 | 724 | 672 |
| 740 x 360 | 320 | 344 | 308 |
| 1280 x 800 (desktop) | no bar | 784 | 784 |

At 360 x 740 a tap on the middle of the bar landed on the toast before and lands on the bar now.

One thing to know: the offset applies to every phone screen, so on the sign-in screen, which has no bar, a toast sits the same distance up.

## Screenshots

Portrait, 360 x 740:

![Portrait before and after](https://github.com/shreyanshverma7/redcell/blob/2528269ce24b896f2578d55eebfe4a3afd2cbb30/toast-portrait-before-after.png?raw=true)

Landscape, 740 x 360:

![Landscape before and after](https://github.com/shreyanshverma7/redcell/blob/2528269ce24b896f2578d55eebfe4a3afd2cbb30/toast-landscape-before-after.png?raw=true)

## Related issue

Closes #761

## Type of change

- [x] Bug fix
- [ ] New feature
- [ ] Refactor or cleanup
- [ ] Docs
- [ ] Other

## Checklist

- [ ] `uv run pytest` passes (not run, no Python files changed)
- [x] `bun run typecheck` and `bun run build` pass (`bun vitest run` too, 894 tests)
- [x] No em-dashes, smart quotes, or AI-sounding copy in code, UI, docs, or commit messages
- [x] The change is focused on a single thing
- [x] UI changes include a screenshot
- [x] Anything security-sensitive was handled per SECURITY.md, not in a public PR
