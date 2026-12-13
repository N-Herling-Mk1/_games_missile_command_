# Brand assets

| Asset | File | Use |
|---|---|---|
| Project image | `docs/media/brand/project_image.png` (1254², about 1.2 MB) | README banner, social preview, front-end splash |
| Tab icon (original) | `docs/media/brand/tab_icon_original.png` (1254²) | untouched source |
| Tab icon (master) | `docs/media/brand/tab_icon_master.png` | the original cropped tight to the streak (+8% margin) so it fills the 16 px tab |
| Favicon set | `favicon/` | front-end page `<head>` |

<p>
  <img src="media/brand/project_image.png" width="260" alt="project image">
  &nbsp;
  <img src="media/brand/tab_icon_master.png" width="120" alt="tab icon">
</p>

**Project image:** the classic Missile Command scene in TRON Ares colours. Incoming red/amber streaks over a cyan domed command base, with red mountains on either side.
**Tab icon:** one incoming warhead streak, square head, red → yellow → white glow.

## Favicon set

| File | Size | For |
|---|---|---|
| `favicon/favicon.ico` | 16 / 32 / 48 | legacy browsers, `/favicon.ico` fallback |
| `favicon/favicon-16x16.png` | 16 | browser tab |
| `favicon/favicon-32x32.png` | 32 | high-DPI tab, bookmarks |
| `favicon/apple-touch-icon.png` | 180 | iOS home screen |
| `favicon/icon-192.png` | 192 | Android / PWA |
| `favicon/icon-512.png` | 512 | PWA splash |

## `<head>` snippet for the front-end page

Paths assume the page sits at the repo root (GitHub Pages from `main`/root):

```html
<link rel="icon" href="favicon/favicon.ico" sizes="any">
<link rel="icon" type="image/png" sizes="32x32" href="favicon/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="favicon/favicon-16x16.png">
<link rel="apple-touch-icon" href="favicon/apple-touch-icon.png">
<meta name="theme-color" content="#04060b">
<meta property="og:image" content="https://n-herling-mk1.github.io/REPO_NAME/docs/media/brand/project_image.png">
```

`og:image` needs an **absolute** URL. Replace `REPO_NAME` once the hub repo name is final.

GitHub's repo **Social preview** (Settings → General) is set by hand. Upload `project_image.png` there.
