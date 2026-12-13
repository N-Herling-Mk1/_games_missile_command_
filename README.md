<p align="center">
  <img src="docs/media/brand/project_image.png" alt="Missile Command" width="420">
</p>

# MISSILE COMMAND // HUB

The front door for my Missile Command games. The games are getting too big to live together, so each game line has **its own repo**. This repo holds the **documentation, design notes, media and links**, not the game code.

> Author: Nathan "Steve_" Herling · Python / pygame · TRON Ares visual identity

---

## The games

| Line | What it is | Status | Repo |
|---|---|---|---|
| **Missile Command 2D** | Atari-style remake in Python/pygame (MVC, synthesized sound), grown into a modded line: hypervisor AIs, hex console, HALO HUD, warhead types, AEGIS / B.A.S.T.I.O.N. | Active, many mod versions; being moved into its own storage repo | `missile_command_2d` *(proposed name, not created yet)* |
| **Missile Command // THEATERS** | New 3-level game: **city → country → planet**. Each level changes how the playfield is laid out. | Concept + playable Python prototype (`mc3` mk0) | `missile_command_theaters` *(proposed name, not created yet)* |

- 2D line feature and version notes: [`docs/GAMES_2D.md`](docs/GAMES_2D.md)
- THEATERS design doc: [`docs/THEATERS_3LEVEL.md`](docs/THEATERS_3LEVEL.md)
- How the repos fit together: [`docs/REPO_PLAN.md`](docs/REPO_PLAN.md)
- What happens next: [`docs/ROADMAP.md`](docs/ROADMAP.md)
- Project image + tab icon: [`docs/BRAND.md`](docs/BRAND.md)

---

## THEATERS at a glance

Each level keeps the same core action (click → interceptor → blast circle) but changes the **shape of the playfield** and **what you run short of**.

| | Level 1 · City | Level 2 · Country | Level 3 · Planet |
|---|---|---|---|
| View | side view | top-down map | polar view (above the pole) |
| What you defend | points on a line | a region | a rotating disk |
| Weapons | fixed batteries | terminal batteries + midcourse site | satellites on orbit rings |
| What runs short | ammo | ammo per layer, radar coverage | ammo, **fuel** ($\Delta v$), time spent moving between orbits |
| New skill | leading shots | reading altitude, choosing the right layer | leading shots on gravity-curved paths, timing orbits |

**Prototype gameplay (mk0, autopilot capture):**

| Level 1 | Level 2 | Level 3 |
|---|---|---|
| ![L1](docs/media/proto_L1_city.jpg) | ![L2](docs/media/proto_L2_national.jpg) | ![L3](docs/media/proto_L3_planetary.jpg) |

A 90 s gameplay video (30 s per level) is attached to this repo's **Releases**, not committed. See [`docs/REPO_PLAN.md`](docs/REPO_PLAN.md#media-policy).

---

## Repo layout

```
README.md               this page
index.html              splash front-end page (GitHub Pages)
.nojekyll               serve the site as-is (no Jekyll build)
docs/
  GAMES_2D.md           the existing 2D line: features, mods, version map
  THEATERS_3LEVEL.md    the 3-level design: levels, mechanics, physics, prototype findings
  REPO_PLAN.md          hub + game repos, size rules, media policy
  ROADMAP.md            staged plan (A/B/C/D workflow)
  BRAND.md              project image, tab icon, favicon <head> snippet
  media/                concept frames + prototype stills
  media/brand/          project image + tab-icon masters
favicon/                tab icon set for the hub front-end page
```

---

## Status legend used in these docs

- **built**: in a working build
- **decided**: design is locked, build not confirmed
- **in progress**: being worked on now
- **planned**: agreed, not started
- **open**: still undecided

Status of the 2D features comes from design notes and **still needs to be checked against the code** when the 2D repo is filled in.

---

## Front-end page

`index.html` is the hub's splash page. It has a live interceptable sky, the boot sequence, game cards, the THEATERS levels and doc tiles.

- **Turn it on:** repo Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
- Links to docs, Releases and the repo are worked out from the Pages URL, so the repo name doesn't need hard-coding. Opened locally, doc tiles fall back to the relative `docs/*.md` files.
- The one hard-coded value is `og:image` in `<head>`, which must be absolute. Replace `REPO_NAME` there (see [`docs/BRAND.md`](docs/BRAND.md)).

