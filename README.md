# Cozmo Mood DJ (Human–Robot Interaction)

Small HRI demo with **Cozmo**: detect a user’s mood (taps or cube color), suggest music (open Spotify links), tell a joke, and ask short reflective questions.

## Why this exists
People often default to generic playlists when they feel low or stressed. This demo explores whether **micro-interactions** with a friendly robot can nudge mood using music + humour, while keeping the flow transparent and lightweight.

## What’s inside
- \`src/app_tap.py\` – tap-based mood detection (quick test in constrained spaces).
- \`src/app_cube.py\` – light-cube color as mood input; adds head movement & short prompts.
- \`docs/mood-music.tex\` (+ PDF) – short write-up of the interaction design.

## Hardware & prerequisites
- Anki **Cozmo** robot + charger + light cubes
- Windows/macOS, Python 3.9–3.11
- Cozmo SDK installed (see below)

## Install
```bash
# Option A (recommended): install from the official SDK repo
git clone https://github.com/anki/cozmo-python-sdk.git
cd cozmo-python-sdk
pip install -e .

# Option B (if available in your environment)
pip install cozmo