<div align="center">

<img src="build/assets/logo.svg" width="96" alt="PDF Controller logo">

# PDF Controller

**A private PDF editor with 55 tools. Free, open source, and it works offline.**

[![CI](https://github.com/A2004-a/pdf-controller/actions/workflows/ci.yml/badge.svg)](https://github.com/A2004-a/pdf-controller/actions/workflows/ci.yml)

[**Download**](#download) · [**Open in your browser**](https://a2004-a.github.io/pdf-controller/) · [Connect an AI assistant](#connect-an-ai-assistant) · [What's new](CHANGELOG.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/editor-dark.png">
  <img src="docs/images/editor-light.png" width="860" alt="The editor with a three-page PDF open: page thumbnails on the left, a highlighted phrase, an email address marked for redaction, and document details on the right">
</picture>

</div>

## Why use it

- **Your files stay with you.** PDFs are edited on your device. There is no account and no upload. Only the [AI tools](#privacy) send text online, and only when you run them.
- **Real editing.** Click a line of text and type. The old text is replaced, not covered.
- **Real redaction.** Marked text is removed from the saved file.
- **AI can do the work.** Claude, Codex and OpenCode can edit PDFs for you through the built-in MCP server.

## Download

Version **2.4.1** · [all files and checksums](https://github.com/A2004-a/pdf-controller/releases/tag/v2.4.1)

| System | Download | Size |
| --- | --- | --- |
| **Mac**, Apple silicon | [.dmg](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-mac-arm64.dmg) | 127 MB |
| **Mac**, Intel | [.dmg](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-mac-x64.dmg) | 133 MB |
| **Windows** | [Installer](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-Setup-2.4.1-x64.exe) or [portable](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-Portable-2.4.1-x64.exe) | 120 or 109 MB |
| **Linux** | [AppImage](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-linux-x86_64.AppImage), [.deb](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-linux-amd64.deb) or [.tar.gz](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-linux-x64.tar.gz) | 107 to 132 MB |
| **Android** | [.apk](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-android.apk) | 13 MB |
| **Any browser** | [Open the web app](https://a2004-a.github.io/pdf-controller/) or [host it yourself](https://github.com/A2004-a/pdf-controller/releases/download/v2.4.1/PDF-Controller-2.4.1-web.zip) | 9 MB |

Every release is built by GitHub from this repository. The Mac app for Apple silicon is the most tested. The Windows, Linux and Android apps are built automatically and have had little hands-on testing, so please [report problems](https://github.com/A2004-a/pdf-controller/issues/new/choose).

<details>
<summary><b>First launch: how to get past the security warning</b></summary>

<br>

The apps aren't signed with a paid developer certificate, so your system may warn you the first time.

- **Mac** (macOS 13 or later): drag the app to **Applications** and open it once. Then go to **System Settings > Privacy & Security** and click **Open Anyway**.
- **Windows:** if SmartScreen appears, click **More info**, then **Run anyway**.
- **Linux:** make the AppImage runnable with `chmod +x PDF-Controller-*.AppImage`, or install the `.deb` with `sudo apt install ./PDF-Controller-*.deb`.
- **Android:** allow your browser or file manager to install apps when asked. This is a test-signed build, so Android may ask you to remove an older version first.

To check a download on a Mac, compare the result of `shasum -a 256 <file>` with `SHA256SUMS.txt` in the release.

</details>

## What you can do

**In the editor**

- Change text, or find and replace it in the whole document
- Highlight, underline, comment, draw, add shapes, stamps and images, and sign
- Redact names, emails and other private text
- Fill in forms
- Reorder, rotate, duplicate, insert, extract and delete pages
- Work in tabs with undo and redo, in light or dark mode. Press `⌘K` or `Ctrl+K` to find any command

**With the 55 tools**

| Group | Tools |
| --- | --- |
| **Convert** (14) | PDF to Word, Excel, PowerPoint, images, text and PDF/A. Word, Excel, PowerPoint, HTML, images, text and scans to PDF |
| **Organize** (8) | Merge, split, remove and extract pages, organize, rotate, N-up and booklet, resize |
| **Edit** (14) | Watermark, page numbers, header and footer, bookmarks, crop, stamps, backgrounds, forms, attachments, metadata and more |
| **Optimize** (4) | Compress, repair, OCR, print production |
| **Security** (4) | Redact, protect with a password, unlock, clean hidden data |
| **Review** (4) | Compare, accessibility check, measure, comments |
| **PDF intelligence** (5) | Search several PDFs, PDF to Markdown, summarize, ask questions, translate |
| **Workflows** (2) | Batch workflow, my tools |

<img src="docs/images/home.png" width="860" alt="The home screen with an Open PDF area and quick links to tools such as Merge, Split and Compress">

## Connect an AI assistant

PDF Controller has an [MCP](https://modelcontextprotocol.io) server with 66 tools, so an assistant can edit PDFs for you. It runs on your computer, and the desktop app needs no browser or Node.js.

1. Install the desktop app.
2. Choose **AI > Connect an AI Assistant…** and pick **Claude Code**, **Codex**, **OpenCode** or **Claude Desktop**.
3. Paste the copied command into a terminal, or the copied JSON into your assistant's settings. Then restart the assistant.

Now ask in plain words, for example:

> Open contract.pdf, change 2025 to 2026, redact every email address, add page numbers and save a copy.

The assistant works on a copy unless you tell it to overwrite the original. It normally runs in the background, and it can work in the window you're looking at if you allow it. The [MCP guide](mcp/README.md) covers setup, every tool and all settings.

## Privacy

- **PDF work happens on your device.** There are no accounts, ads or tracking.
- **Three tools go online by default, and only when you run them:** Summarizer, Ask PDF and Translate. They send text from your PDF to an AI service. By default that is [Pollinations](https://pollinations.ai). For confidential files, open **AI settings** in the tool and choose **Local AI on this device** (needs [Ollama](https://ollama.com)). Summarizer and Ask PDF also have an offline mode without AI.
- **OCR** includes English. Other languages are downloaded once, the first time you use them.
- **A connected AI assistant** can read the PDFs you ask it to open, and what it reads goes to that assistant's provider.

Found a security problem? See [SECURITY.md](SECURITY.md).

## Known limits

- Text is edited line by line. It doesn't reflow through a paragraph.
- New text in scripts outside the included Latin fonts, such as Bengali or Chinese, is saved as an image and can't be searched.
- Editing a digitally signed PDF breaks its signature. The app warns you first.

The [audit](docs/AUDIT.md) has the full list, speed measurements and a comparison with other editors.

## Run it from source

The web app has no build step. Open `index.html` in a browser, or:

```bash
git clone https://github.com/A2004-a/pdf-controller.git
cd pdf-controller
npm start
```

To run the desktop app from source, you need Node.js 22 or later:

```bash
npm --prefix desktop install
npm run desktop
```

| Command | What it does |
| --- | --- |
| `npm run validate` | Checks links, code, versions and leaked secrets |
| `npm run test:engine` | Tests how PDFs are written |
| `npm run test:mcp` | Runs 31 MCP checks from start to finish |
| `npm run test:app` | Tests the editor window and every MCP tool |
| `npm run check` | Runs the first three |
| `npm run bench` | Measures speed |

The [development notes](docs/DEVELOPMENT.md) explain the code and how to make a release.

## Contribute

Bug reports, ideas and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Bundled fonts and libraries are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
