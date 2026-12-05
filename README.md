# Genshin Impact Checklist

A lightweight, single-file Daily / Weekly / Monthly / Per-Patch checklist for *Genshin Impact*, focused on zero resource waste and minimal daily playtime.

**Live Page:** https://zacmks.github.io/genshin-checklist/

## Features

- **Single self-contained HTML file** ([`index.html`](./index.html)) — zero build step, zero external dependencies; works on GitHub Pages or directly offline via `file://`.
- **Chronological single-screen layout:** `Daily` banner on top (pairing `Original Resin` with the Daily Primos Loop and `Furnishing` with Serenitea Pot), `Weekly` (with integrated `Parametric Transformer`) on the left, `Monthly & Bi-Weekly` + `Per Patch` on the right.
- **Original Resin Refill Tracker:** Docked under the Daily Primos Loop — enter current Resin (`0–200`) for a live countdown (`1` per 8 minutes, cap `200`, local clock completion time) synced across devices via UTC timestamps.
- **Furnishing Craft Timer:** Docked under Serenitea Pot — quick Trust Rank 10 presets (`8h` / `10h` / `12h` for 2★ / 3★ / 4★) plus a collapsible `Set` (`0–16h`, `0–59m`) drawer, live progress bar, local completion clock, and Ready-to-Claim highlight synced via Gist.
- **Parametric Transformer Rolling Cooldown:** Pinned at the top of `Weekly` with an independent **6d 22h** rolling UTC countdown that auto-unchecks when ready, survives Monday resets, and includes an inline **Set** drawer synced via Gist.
- **04:00 Server Reset Countdowns & Auto-Reset:** Supports Local Time, America (UTC-5), Europe (UTC+1), and Asia/TW-HK-MO (UTC+8), with independent auto-resets for the 1st and 16th of the month.
- **Custom Tasks:** Add or hide tasks per section, or restore defaults anytime.
- **Offline-First + Optional GitHub Secret Gist Sync:** Progress is always saved immediately to browser `localStorage` (`genshin_checklist_v1`). Optionally connect a Secret GitHub Gist to sync progress across devices/browsers with zero server setup.
- **Markdown Mirror:** [`genshin_impact_checklist.md`](./genshin_impact_checklist.md) mirrors the default checklist in plain Markdown.

## Optional Cross-Device Sync (GitHub Secret Gist)

1. Create a **Secret Gist** at https://gist.github.com with filename `genshin_state.json` and initial content `{}`.
2. Create a **Classic Personal Access Token** at https://github.com/settings/tokens/new with **only** the `gist` scope checked (no repo or account scopes).
3. Click **`☁ Sync`** in the checklist header, paste your Gist ID (or URL) and token, and click **Save & Sync**.

### Privacy & Security
- Credentials are stored **only** in your browser's `localStorage` (`genshin_checklist_sync_v1`) and are never uploaded to the Gist or stored in this repository.
- Anyone visiting the hosted page sees their own independent local checklist.
