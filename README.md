<p align="center"><img src="assets/icon.png" width="180" alt="Last One app icon"></p>

# Last One

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-C0141C.svg)](LICENSE) [![Secret scan](https://github.com/0xhatter/last-one-widget/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/0xhatter/last-one-widget/actions/workflows/secret-scan.yml) [![Checksums](https://github.com/0xhatter/last-one-widget/actions/workflows/checks.yml/badge.svg)](https://github.com/0xhatter/last-one-widget/actions/workflows/checks.yml)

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
| `assets/` | The Last One icon and the repo's social preview card. |

## The pack

| Closed | Open |
| --- | --- |
| <img src="design/pack-closed.png" width="200"> | <img src="design/pack-open.png" width="200"> |

See [design/](design/) for proportions, colours and the lid motion.

## Privacy

Each person who builds the widget keeps their own count on their own account. The widget sends nothing anywhere and needs no permissions.

![Dark mode](screenshots/dark-mode.png)

## Contributing

Bug reports, ideas and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; the short version: no outside access, original artwork only, and the checker must pass in every size. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md), and report security problems privately (see [SECURITY.md](SECURITY.md)). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

The code, docs, screenshots and the widget's drawn pack are MIT. See [LICENSE](LICENSE).

The Last One icon in [`assets/`](assets/) is **not** covered by the MIT licence: all rights reserved. Please don't reuse it in your own copies; give your version its own icon.
