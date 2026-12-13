# Repo plan: hub + game repos

The games are too big for one repo. Plan: **one hub** (this repo, docs only) plus **one repo per game line**. All on free GitHub.

```mermaid
flowchart TD
    HUB["HUB (this repo)<br/>docs · design · media · links"]
    MC2D["missile_command_2d<br/>(proposed)<br/>all mod versions, one folder each"]
    THEA["missile_command_theaters<br/>(proposed)<br/>mc3 engine + levels + tools"]
    BLEND["_blender_mk1_<br/>(exists)<br/>BASTION mech → sprite sheets"]
    WEB["personal site<br/>(later)<br/>pygbag builds"]
    HUB --> MC2D
    HUB --> THEA
    HUB --> BLEND
    MC2D -.->|sprite sheets| BLEND
    THEA -.->|ports 2D extras| MC2D
    MC2D -.-> WEB
    THEA -.-> WEB
```

Repo names marked *(proposed)* are placeholders until created.

---

## What lives where

| Repo | Holds | Does **not** hold |
|---|---|---|
| **Hub** (this) | README, design docs, version map, concept images, small stills | game code, voice caches, videos |
| `missile_command_2d` | every mod version (one folder each), its own README with the version table, `hyper_cache` for the **latest build only** (`.ogg`) | videos, Blender sources, older voice caches |
| `missile_command_theaters` | `mc3` engine, `main.py`, levels, `tools/` (smoke test, gameplay recorder), README | voice caches beyond what the current build needs, videos |
| `_blender_mk1_` | Blender sources, render scripts, exported sprite sheets | game code |

If one game line outgrows a single repo (the 2D line has many versions), split it by era, e.g. `missile_command_2d_mod1-6` and `missile_command_2d_mod7+`, and list both in the hub. That's the "1–2 games per repo" rule.

---

## Size rules (free GitHub)

From GitHub's docs ([about large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)):

- Git warns on any file **> 50 MiB** and GitHub **blocks files > 100 MiB**.
- Uploading through the browser is limited to **25 MiB** per file.
- **Release assets** have no limit on total size or bandwidth; each file must be **< 2 GiB**.
- Git LFS exists, but its free quota on personal accounts is small and bandwidth is metered. Avoid LFS; use Releases.

House rules that follow:

1. **No videos in git history.** Gameplay captures go on **Releases** as assets, and the README links them.
2. **Voice caches:** latest build only, `.ogg`. Older builds get a `REGENERATE_VOICES.md` note instead of the files.
3. **Images in the hub:** concept frames and stills, ideally < 500 KB each. Exception: brand masters in `docs/media/brand/` (the project image is about 1.2 MB).
4. **Packaged builds** (pygbag bundles, PyInstaller `.exe`) are **release assets**, never committed.
5. Check before each commit: `git count-objects -vH` (repo size) and a check for files > 20 MB.

---

## Media policy

| Media | Where |
|---|---|
| Concept frames (`docs/media/concept_*.png`) | hub, committed |
| Prototype stills (`docs/media/proto_*.jpg`) | hub, committed |
| Project image + tab-icon masters (`docs/media/brand/`) | hub, committed |
| Favicon set (`favicon/`) | hub, committed (used by the front-end page) |
| Gameplay videos (`*.mp4`) | hub **Release** asset, e.g. `theaters-mk0` |
| Voice caches | game repo, latest build only |
| Sprite sheets | the game repo that uses them; sources in `_blender_mk1_` |

---

## Workflow note

Repos are created and pushed by me (Steve) only. Drops into any of these repos arrive as **one combined zip, extracted flat** at the repo root.
