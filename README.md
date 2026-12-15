# Last One

A daily tally on a flip-top pack, as a Home Screen widget for the Claude app on iPhone and iPad.

Log a half or a whole with one tap, undo a mistake, and see the time since the last one and the last 7 days. The red lid flips open on each add, a filter tip drops into the pack, and the lid shuts again. A lid button keeps it open while you add more.

![Every size, after a few taps](screenshots/all-sizes-after-taps.png)

## Build it with your own Claude

1. Get the three files in [`claude-widget/`](claude-widget/): `widget.js`, `widget.json`, `look.json`.
2. Open a new chat in the Claude app and paste the prompt from **[BUILD_WITH_CLAUDE.md](BUILD_WITH_CLAUDE.md)**.
3. Add **Widgets** from Claude to your Home Screen and pick **Last One**.

Needs iOS 26.4 or later and the newest Claude app.

## What's here

| Path | What it holds |
| --- | --- |
| `claude-widget/widget.js` | The widget code. |
| `claude-widget/widget.json` | Its settings: no websites, no location, no connected apps. |
| `claude-widget/look.json` | Its art direction. |
| `claude-widget/SHA256SUMS` | Checksums, so Claude can confirm the files are complete. |
| `BUILD_WITH_CLAUDE.md` | Step-by-step guide and the prompt to paste. |
| `screenshots/` | Every size at the start, after taps, in dark mode, and the lid motion. |
| `design/` | The pack design: closed and open renders, proportions, colours, parts and motion. |

## The pack

| Closed | Open |
| --- | --- |
| <img src="design/pack-closed.png" width="200"> | <img src="design/pack-open.png" width="200"> |

See [design/](design/) for proportions, colours and the lid motion.

## Privacy

Each person who builds the widget keeps their own count on their own account. The widget sends nothing anywhere and needs no permissions.

![Dark mode](screenshots/dark-mode.png)

## Licence

MIT. See [LICENSE](LICENSE). The pack design is original artwork and uses no tobacco brand's marks; please keep it that way in your copies.
