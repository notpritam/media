# media

Static media assets (images, GIFs, video, cover art) for [@notpritam](https://github.com/notpritam)'s projects, blog posts, and social cards. Public and CDN-friendly so they can be hot-linked from anywhere — Hashnode, README files, tweets, slides.

## How to use

Serve any file through **jsDelivr** (cached, fast, CORS-open):

```
https://cdn.jsdelivr.net/gh/notpritam/media@main/<path>
```

Or straight from GitHub raw (no CDN cache):

```
https://raw.githubusercontent.com/notpritam/media/main/<path>
```

> Tip: pin to a tag or commit instead of `@main` for immutable URLs, e.g. `@v1`.

## Index

### `limpet/` — [limpet](https://github.com/notpritam/limpet) launch assets

| File | What it is |
|---|---|
| `cover.png` | 1200×630 social / blog cover (OG image). |
| `hero.png` | Landing-page hero (centered). |
| `failover-connected.png` | Product shot — drive connected, folder linked to the SSD. |
| `failover-unplugged.png` | Product shot — drive unplugged, failed over to a real local folder. |
| `problem-fix.png` | The problem vs. the fix, editorial split. |
| `limpet-launch.gif` | ~25s looping preview of the launch animation. |
| `limpet-launch.mp4` | Full 1080p launch video (H.264, silent). |
| `blog.md` | Reference copy of the Hashnode post. |

Example:

```markdown
![limpet](https://cdn.jsdelivr.net/gh/notpritam/media@main/limpet/cover.png)
```
