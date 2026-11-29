# Web Embed

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/notenerd)

Embed any website as a live, interactive browser view inside an Obsidian note.

## Usage

Create a fenced code block with the language tag `browser` and put the URL on its own line:

```browser
https://example.com
```

The site loads inside the note at the configured height. You can scroll, click, and interact with it just like a normal browser tab.

## Settings

Open Settings → Web Embed to configure:

| Setting | Default | Description |
| --- | --- | --- |
| Embed height (px) | 300 | Height of the embedded browser view |

## Notes

- Desktop only — Obsidian's `<webview>` element is not available on mobile.
- URLs must begin with `https://` or `http://`. An inline error is shown otherwise.
- Some sites block embedding via `X-Frame-Options` or `Content-Security-Policy`; if a page shows ⚠️ Could not load page, the site is blocking the embed.

## License

MIT — see LICENSE.

## Support

Web Embed is free and built by one person. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/notenerd). It helps keep the plugin maintained.
