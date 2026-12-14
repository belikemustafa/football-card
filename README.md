# Pitch Clash — Tactical Football Card Duel

A fast, tactical 7-a-side football card duel featuring 100 modern stars and all-time legends. Scout your rival's full squad, manage 3-pip stamina, trigger high-press counter-attacks, and bury live 1v1 finishes past legendary keepers across a 90-minute match.

**Live App:** [https://football-card.pages.dev](https://football-card.pages.dev)

---

## Gameplay & Tactical Features

- **100-Player Database with Signature Traits:** 26 Attackers (`ATT`), 32 Midfielders (`MID`), 28 Defenders (`DEF`), and 14 Goalkeepers (`GK`), with **Icon Gold Foil** (`92+` OVR), **Star Cobalt** (`89–91` OVR), and **Pro** styling. Every player carries a signature playstyle trait (`Sniper`, `Blitz`, `Flair`, `Maestro`, `Anchor`, `Cannon`, `Wall`, `Wingback`, `Reflex`, or `Sweeper`) that grants tactical bonuses when their specialty play triggers.
- **Full Squad Scouting (No Blind Guessing):** Inspect every card in your opponent's 7-card squad from the live top scouting bar—including their ratings, traits, and real-time stamina—so every matchup is a genuine football read.
- **Manager Tactics & Halftime Adjustments:** Choose a formation style before kickoff and optionally switch at **Half-Time (`45'`)**:
  - **Tiki-Taka (4-3-3):** `+3` in Midfield attacks and `+2` Momentum on build-up wins.
  - **Gegenpress (4-2-3-1):** `+3` in Midfield defense and extra Momentum on turnovers.
  - **Direct Strike (3-4-3):** `+3` on Power Strikes & Long Shots, plus attackers resist fatigue penalties.
- **3-Pip Stamina & Squad Rotation:** Outfield cards have 3 stamina bars (`Fresh +2`, `Warm 0`, `Tired -4`, `Exhausted 0/3` must rest). Standard plays cost `1⚡`, Overdrive plays cost `2⚡`, and benched cards recover `+1⚡` every turn.
- **3-Zone Tactical Pitch:**
  - **Zone 1 — Midfield:** Attack with **Through Ball** (`1⚡`), **Wing Blitz** (`2⚡`, `+4` power & `+3 Overlap` carry-over into the Box), or **Long Shot** (`2⚡`). Defend with **Hold Shape** (`1⚡`), **High Press** (`2⚡`, `+4 DEF` — winning triggers an instant **Counter-Attack** straight to the opponent's Penalty Box!), or **Drop Deep** (`0⚡` — entire squad recovers `+2⚡` stamina and gains a **`+4 Low Block`** wall in the Box).
  - **Zone 2 — Penalty Box:** Attack with **Skill Dribble** (`DRI`, `+10%` 1v1 shot bonus), **Power Strike** (`SHO`), or **Finesse Combo** (`2⚡`, hybrid `(DRI+SHO)/2 + 3`, immune to counter penalties). Defend with **Contain** (`+2 DEF`, zero guess risk), **Block Shot** (`+5` vs Power / `-3` vs Dribble), or **Slide Tackle** (`+5` vs Dribble / `-3` vs Power).
  - **Zone 3 — Live Goal-Mouth Showdown:** Beat the defense to enter an animated 1v1 Goal-Mouth duel scaled by `SHO vs GK SAV`. Time the cursor in the **Skill Shot / Reflex Save** gauge (or toggle **Pure Stats** in the top bar for pure tactical resolution).
- **Momentum, Halftime & Golden Goal:** Winning consecutive duels builds a 3-bar **Momentum** meter (`2 = +2`, `3 = On Fire +4` & `+6%` shot bonus). Matches run 14 plays (`90'`, Halftime at `45'` with `+1⚡` squad recovery) and enter **Golden Goal** if tied at `90'`.
- **AI Difficulties & 2-Player Local:** Play vs **Club / Pro / Legend AI** (which scouts your squad and stamina) or **2-Player Local** pass-and-play with privacy handoff screens.

---

## Visual Polish & Animations

- **Collector Foil Cards:** Shield-notched card geometry with holographic foil glint, 3D subtle pointer tilt on desktop, live stamina pips, upgraded collared SVG jerseys, and TheSportsDB player cutouts when served over HTTP/HTTPS.
- **Choreographed Pitch Motion:** Sliding football radar token, card launch/clash impact animations with shockwave particles and arena shake, animated tug-of-war stat bars, SVG goal net ripple and diving keeper animation, and gold confetti bursts on goals—all respecting `prefers-reduced-motion`.
- **Accessible Native Dialogs & Mobile Support:** Built with native HTML `<dialog>` modals, responsive breakpoints (`1020px` down to `360px` phones), `env(safe-area-inset-*)` padding, and synthesized Web Audio match SFX.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, and ES6+ JavaScript in a single self-contained [index.html](index.html)
- **Audio & Graphics:** Web Audio API (synthesized SFX), inline SVG pitch, goal mouth, and jersey kits, Google Fonts (`Barlow Condensed`, `Inter`, `JetBrains Mono`)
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
