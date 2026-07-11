# Lingo Mark — browser extension (downloads)

This repository is the **public download host** for the
[Lingo Mark](https://github.com/ryan-alexander-zhang/lingo-mark)
browser extension. It contains **only the built, installable artifacts** — the
extension source is maintained in a separate, private repository and published
here by CI.

## Download & install

Grab the latest build from **[Releases](../../releases/latest)**:

- **Chrome / Edge / Brave** — `lingo-mark-<version>-chrome.zip`
- **Firefox** — `lingo-mark-<version>-firefox.zip`

Then load it manually:

- **Chromium:** unzip → open `chrome://extensions` → enable **Developer mode** →
  **Load unpacked** → select the unzipped folder.
- **Firefox:** open `about:debugging#/runtime/this-firefox` → **Load Temporary
  Add-on** → select the `.zip`.

Manually-installed extensions do **not** auto-update — re-download to upgrade. A
Chrome Web Store listing (with auto-update) is planned as the primary channel.

## Verifying a download

Each release includes a `.sha256` checksum next to every zip. Verify before
loading:

```sh
shasum -a 256 -c lingo-mark-<version>-chrome.zip.sha256
```

## Feedback

Hit a bug or have an idea? **[Open an issue](../../issues/new/choose)** — pick
_🐛 Something isn't working_ or _💡 Idea or feature request_. Including your
browser and the extension version helps us help you faster.

## Notes

- Releases are published automatically by the source repo's CI; this repo does
  not accept source contributions.
- You need an **API key** from your Lingo Mark app (Settings → API keys) to
  connect the extension.
