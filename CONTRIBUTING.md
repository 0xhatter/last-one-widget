# Contributing to Last One

Thanks for helping. Last One is a small Claude widget, so most changes are to one file: `claude-widget/widget.js`.

## Ways to help

- **Report a bug:** open an issue with the **Bug report** form. Say which widget size, light or dark mode, and what you saw. A screenshot helps.
- **Suggest an idea:** open an issue with the **Idea** form first, so we can agree on it before you build it.
- **Send a change:** fork the repo, make the change on a branch, and open a pull request.

## How the widget is built

- `claude-widget/widget.js` is the whole widget. The pack is drawn in code in `packArt` and `pack`; see [design/README.md](design/README.md) for its proportions, colours and motion.
- `claude-widget/widget.json` holds its settings. It must keep `"hosts": []`, `"location": false` and `"connector": null`.
- `claude-widget/look.json` is its art direction.

## Making a change

1. Build your changed widget with Claude, using the prompt in [BUILD_WITH_CLAUDE.md](BUILD_WITH_CLAUDE.md). Claude runs the widget checker, and it must pass with no faults in every size.
2. If the look changed, update the pictures in `screenshots/` and, for the pack, in `design/`.
3. Update the checksums, from inside `claude-widget/`:
   ```sh
   sha256sum widget.js widget.json look.json > SHA256SUMS
   ```
4. Add a line under **Unreleased** in [CHANGELOG.md](CHANGELOG.md).
5. Open a pull request and fill in its checklist. The **Secret scan** and **Checksums** checks must pass.

## Ground rules

- **No outside access.** No web images, websites, location, connected apps or logins. Pull requests that add any of these will be closed.
- **Original artwork only.** The widget's drawn pack stays original: no real brand's name, logo, crest or lettering. Don't change or reuse the icon in `assets/`; it isn't MIT-licensed.
- **The same box everywhere.** Every widget size draws the same pack; change its size, not its design.
- **No personal data** in issues, code or screenshots, and never your own counts.
- Be kind. See the [Code of Conduct](CODE_OF_CONDUCT.md).

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE).
