# J.A.R.V.I.S - v4 (Vosk offline STT via Python sidecar)

## How it works

Speech recognition runs in a Python sidecar process (`sidecar/vosk_sidecar.py`) that Electron spawns automatically at startup.
The two processes talk over stdin/stdout using newline-delimited JSON.

This replaces the old `vosk` npm package, so `npm install` no longer needs native addon builds.

## Prerequisites

### 1. Node.js and Electron dependencies
```bash
npm install
```

### 2. Python 3.8+
Make sure `python` (or `python3`) is on your PATH.

### 3. Vosk Python package
```bash
pip install vosk
```

## Run in development
```bash
npm start
```

On first launch JARVIS downloads the Vosk small English model once and stores it in `%APPDATA%\jarvis\vosk-models`.

## Build
```bash
npm run build:portable
npm run build:installer
```

The `sidecar/` folder is included as an `extraResource` in the built package.
End-user machines still need Python plus `pip install vosk` unless you later bundle Python yourself.

## Windows auto-update releases

JARVIS now uses GitHub Releases as the real auto-update backend for the Windows NSIS installer build.
Portable builds can still be created, but they do not support in-app updates.

### What ships to users
- `npm run build:installer`
  Produces the NSIS installer that can receive in-app updates from GitHub Releases.
- `npm run build:portable`
  Produces a portable executable for manual or offline use only.

### One-time `.env` setup
Fill these values into `.env` once:

```env
JARVIS_GITHUB_OWNER=your-github-user-or-org
JARVIS_GITHUB_REPO=your-public-repo
GITHUB_TOKEN=github-personal-access-token
JARVIS_RELEASE_CHANNEL=stable
```

Optional values:

```env
JARVIS_RELEASE_NOTES_FILE=release-notes\1.0.1.md
JARVIS_RELEASE_NAME=JARVIS 1.0.1
```

Notes:
- Use a public GitHub repository for normal end-user auto-updates.
- The GitHub token is only used on your machine for publishing. It is stripped out of the packaged runtime `.env`.
- `JARVIS_RELEASE_CHANNEL=stable` is the normal default. Stable releases publish GitHub-compatible `latest.yml` metadata.

### Release workflow
1. Bump `version` in `package.json`.
2. Optional: update `JARVIS_RELEASE_NOTES_FILE` or `JARVIS_RELEASE_NAME` in `.env`.
3. Run:

```bash
npm run publish:release
```

Optional one-off overrides:

```bash
npm run publish:release -- --notes release-notes\1.0.2.md
npm run publish:release -- --release-name "JARVIS 1.0.2"
```

### How update clients work
1. `npm run publish:release` builds the Windows NSIS installer and publishes the installer, blockmap, and updater metadata to GitHub Releases.
2. Installed JARVIS clients check GitHub Releases on startup and periodically afterwards.
3. When a newer version exists, JARVIS prompts the user to download and later restart to install.
4. Portable builds stay manual-only and are not treated as updater-capable.

### Validation rules
- NSIS installer builds fail early if `JARVIS_GITHUB_OWNER` or `JARVIS_GITHUB_REPO` is missing.
- `npm run publish:release` fails early if `GITHUB_TOKEN` or `GH_TOKEN` is missing.
- Legacy generic/file feed settings such as `JARVIS_UPDATE_BASE_URL` are rejected.
- Generated installer metadata is checked to confirm it points at the GitHub provider.

## Hotkey
`Ctrl + J` toggles the HUD overlay.

## Wake word
Say `Jarvis` or `Hey Jarvis` to activate the HUD hands-free.
