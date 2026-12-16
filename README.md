# Harmonizer — a self-hosted creative browser lab

**A retro "desktop of the web" that boots a shelf of from-scratch tools — a
beat-sliced audio re-looping engine, image transforms, a profile builder, a voxel
sandbox — each its own app, served live from a VPS.**

![The Internet Discotheque — a draggable retro desktop that launches the lab's tools](docs/media/landing.png)

*The live landing at **[harmonizerlabs.cc](https://harmonizerlabs.cc)** — a from-scratch draggable desktop environment, built in the browser, that launches every tool below.*

## Why it's hard

The lab is one Flask server and a static shell that mount several independent
front-ends behind a single nginx host. The audio engine does real beat-grid
analysis and builds seamless loops, canons, and phase-shifted layers from an
*uploaded* track — not a library of pre-cut samples. The rest of the site is a
practical playground for media processing, browser visuals, and small interactive
apps.

## What's in the lab

| Tool | What it does | Entry point |
|---|---|---|
| **Internet Discotheque** | Draggable retro-desktop launcher for everything below | `frontend/index.html` |
| **Harmonizer Music Lab** | Beat-sliced audio re-looping — canon / jukebox / eternal / phase-shift | `frontend/musiclab.html`, `backend/app.py` |
| **Night Library** | Local audiobook browser and player | `frontend/night-library.html` |
| **Eldrichify** | Upload-based image transformation | `frontend/eldrichify.html`, `backend/eldrichify.py` |
| **OurSpace** | A MySpace-style profile builder | `frontend/ourspace.html` |
| **VENPOD** | Early voxel / WebGPU experiment | `venpod/` |

Related projects that used to live here now have their own repositories:
CodeSniff (`asajid2-cell/CodeSniff`), hl-auth (`asajid2-cell/hl-auth`), and the
Playwright helper (`asajid2-cell/playwright-code`).

## Run it

```bash
cp .env.example .env          # set SECRET_KEY; leave optional keys blank
docker compose up --build     # → http://localhost:5000
```

The Internet Discotheque songs are a private submodule at `frontend/assets/audio`
(`asajid2-cell/harmonizer-assets`). Clone with `--recurse-submodules` or run
`git submodule update --init` before building.

---

*Everything below is engineering detail.*

## Where to look in the code

| Area | Path |
|---|---|
| Retro desktop launcher | `frontend/index.html` |
| Audio analysis + looping | `backend/app.py`, `frontend/musiclab.html`, `frontend/js/` |
| Image transforms | `backend/eldrichify.py` |
| Flask server + routing | `backend/app.py` |
| Deploy | `Dockerfile`, `docker-compose.yml` |

## Run without Docker

```bash
python -m venv .venv && . .venv/Scripts/activate   # PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python backend/app.py
```

Prerequisites: Python 3.11 and `ffmpeg` for audio.

## Known limits

- **The load-bearing tools are the launcher and the Music Lab.** Night Library,
  OurSpace, and VENPOD are working prototypes.
- **Heavy assets stay out of Git** — model checkpoints (Eldrichify), the Emscripten
  SDK (VENPOD), and local runtime data (uploads, audiobooks, profiles) are ignored;
  those features need the assets provided locally.
- **Integrations need their services** — the LMS/Spotify, Camera Room, and Watch
  Together features assume the corresponding hosts are configured.

## License

MIT — see [LICENSE](LICENSE).
