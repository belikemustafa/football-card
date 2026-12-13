# Pitch Clash — Tactical Football Card Game

A fast, 7-a-side tactical football card duel featuring 100 modern stars and all-time legends. Draft a balanced squad, win Midfield, outsmart your opponent's defender in the Penalty Box, and beat the goalkeeper across a 90-minute match.

**Live App:** [https://football-card.pages.dev](https://football-card.pages.dev)

---

## Gameplay & Features

- **100-Player Database:** 26 Attackers (`ATT`), 32 Midfielders (`MID`), 28 Defenders (`DEF`), and 14 Goalkeepers (`GK`), with Icon styling for `92+` OVR players and Star styling for the rest.
- **Balanced 7-a-Side Draft:** Each match deals two balanced 7-card squads (`2 ATT`, `2 MID`, `2 DEF`, `1 GK`) paired closely by OVR rating.
- **Clear 3-Stat + GK System:** Outfield cards use **DRI** (Dribbling), **SHO** (Shooting), and **DEF** (Defending); goalkeepers use **SAV** (Saving). On any stat tie, Attack wins.
- **2-Zone Pitch Progression:**
  - **Zone 1 — Midfield:** Choose **Advance** (`DRI` vs `DEF`, where `MID` cards gain `+4` attacking / `+2` defending) to enter the box, or fire a **Long Shot** straight at the goalkeeper (`15%–45%` goal chance).
  - **Zone 2 — Penalty Box (Tactical Read):** Attacker chooses **Power Shot** (`SHO`) or **Dribble Past** (`DRI`) with `+4` bonus for `ATT` cards; Defender (`+2` for `DEF`) guesses **Block Shot** or **Slide Tackle**. A correct read grants `+8 DEF`; fooling the defender grants `+8 ATT`. Winning the box duel triggers a 1v1 shot vs the GK (`52%–90%` goal chance) with an animated shot-meter needle.
- **1-Turn Rest Rotation:** Played outfield cards rest for 1 turn (on a Long Shot, only the attacker's card rests), requiring smart squad rotation across **15 plays** (`6'` per play = `90'`). Tied matches at `90'` enter **Golden Goal** where the next goal wins.
- **Play vs AI or 2-Player Local:**
  - **Kick Off vs AI:** Opponent logic prioritizes midfielders in Zone 1, preserves finishers/defenders for Zone 2, weighs attacker stat tendencies when defending the box, and takes situational long shots.
  - **2-Player Local:** Pass-and-play mode with a privacy screen between turns so selections stay hidden.
- **Broadcast UI & Synthesized Audio:** Sticky broadcast scorebug, live 1-line commentary ticker, goal celebration overlay, full-time summary (`Shots`, `GK Saves`, `Duels Won`), mute/unmute toggleable Web Audio API sound effects, and `Enter`/`Space` shortcut to advance after a clash.
- **Instant SVG Kits + Player Cutouts:** Renders custom team-colored SVG kits immediately with optional player portrait cutouts fetched from TheSportsDB when served over HTTP/HTTPS.

---

## Mobile & Phone Compatibility

Designed for smooth play on phones (`360px–430px` viewports), tablets, and desktops:

- **Responsive Phone Layouts:** Dedicated breakpoints (`980px`, `780px`, `640px`, `480px`) reflow the 7-card squad into a 2-column grid on narrow phones, pair the attacker/defender cards side by side above the center action controls, and wrap the broadcast scorebug cleanly.
- **Safe-Area & Touch Support:** Uses `env(safe-area-inset-*)` padding for notched screens and modals, `touch-action: manipulation`, enlarged mobile tap targets (`40px–48px`), and `@media (hover: none)` rules to avoid sticky hover states on touchscreens.
- **Virtual Keyboard Viewport Stability:** Uses `interactive-widget=overlays-content`, a width-locked `--stable-vh` CSS variable that avoids layout shifts when the software keyboard appears, `16px` input font sizing on mobile/coarse pointers to prevent iOS Safari auto-zoom, and scroll-position restoration on input blur so the screen does not jump when entering a club name.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, and ES6+ JavaScript in a single self-contained [index.html](index.html)
- **Audio & Graphics:** Web Audio API (synthesized SFX), inline SVG pitch markings and player kits, Google Fonts (`Barlow Condensed`, `Inter`, `JetBrains Mono`)
- **External API (Optional):** TheSportsDB API for player cutouts (gracefully falls back to SVG kits offline or on `file://`)
- **Hosting:** Cloudflare Pages ([football-card.pages.dev](https://football-card.pages.dev))

---

## Run Locally

No build step or dependencies required:

1. **Quick open:** Open `index.html` directly in any modern browser (uses built-in SVG player kits).
2. **Local server (recommended for player cutout images):**
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.