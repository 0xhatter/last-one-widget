# Build Last One with your own Claude

You need:

- An iPhone or iPad on **iOS 26.4 or later**, with the **newest Claude app**.
- A Claude chat that can make widgets. If Claude says this chat can't make widgets yet, update the app or try a new chat.

## 1. Give Claude the three widget files

Pick one way. The first is the most reliable.

- **Attach the files.** Download `widget.js`, `widget.json` and `look.json` from the [`claude-widget`](claude-widget/) folder (open each file, then the download button) and attach all three to a new Claude chat.
- **Connect GitHub.** If you use Claude's GitHub connection, add this repository to the chat.
- **Paste the link.** Paste this repository's link in the chat. Claude downloads the raw files itself.

## 2. Paste this prompt

```
Make me an iPhone Home Screen widget for the Claude app: "Last One", from the files I've given you
(widget.js, widget.json and look.json from the claude-widget folder of the Last One repository).
If I gave you only the repository link, download the three raw files from its claude-widget folder
with your shell, not as a web page summary.

1. Check the files are complete and unchanged: compare their SHA-256 with claude-widget/SHA256SUMS
   if you have it. widget.js is about 16 KB and ends with "};".
2. Use the iPhone widget builder skill. Put the three files, exactly as they are, in a new widget
   folder, run its checker, look at every size it draws, and publish them as one new private widget
   for me. Change nothing unless the checker reports a fault; then fix only that fault and keep the
   design.
3. Do not add web images, connected apps, location, or anything that needs a login. The widget
   needs none of them.
4. When it is published, tell me how to add it to my Home Screen.

What the widget should look like, so you can check it: a daily tally with +1, +½, undo and a lid
button; heading "Smoked today"; a flip-top pack (carton-white front, red laurel medallion with a
gold ring and "1", the "Last One" wordmark, a red double rule, a red lid with a gold rule) that is
the same design in every size; each logged entry is a filter tip in the open pack; the lid lifts
up and back on each add and shuts a few seconds later; medium and larger sizes show the time since
the last one, and large sizes show the last 7 days.
```

## 3. Add it to your Home Screen

Open the chat in the Claude app on your iPhone or iPad. Add **Widgets** from Claude to your Home Screen, then touch and hold it, choose **Edit Widget**, and pick **Last One**.

## Good to know

- **Your count is yours.** It stays on your account. Nobody else, including the person who made this repo, can see it.
- **No access needed.** The widget contacts no websites and asks for no location, connected apps or logins. If Claude asks to allow any of those, something has changed: stop and check the files.
- **It hides when locked.** Counts and times are marked private, so iOS can hide them on a locked phone.
- **Checking for changes.** If a file doesn't match `SHA256SUMS`, it isn't the published version.
