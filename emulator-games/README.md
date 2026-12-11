# Sentient Emulator Games

This folder adds a searchable, filterable retro-game catalog to Sentient.

## Install

Place this folder at `public/emulator-games/` in the Sentient static site.

It expects the existing emulator runtime and catalog at:

`public/unblocked-games-main/webretro/`

That sibling folder supplies `roms.json`, ROM files, thumbnails, and the WebRetro player. Keep it in place. This commit contains the launcher page only; it does not include the full WebRetro runtime or the rest of the Sentient website.

Open `/emulator-games/` directly, or link to it from the arcade page. To show the card in the arcade, add a launcher link to `emulator-games/index.html`.

Only use ROMs you have the legal right to use.
