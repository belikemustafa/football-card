# Pitch Clash — Football Dice Card Game

A fast, phone-first football dice & trading card game inspired by tabletop TCGs (Active Spot, Bench substitutions, prize-point goals) featuring 100 modern stars and all-time legends. Roll 3 tactical dice, lock your best rolls, fire your Active player's signature moves, sub fresh legs from your bench, and beat the keeper in live dice showdowns.

**Live App:** [https://football-card.pages.dev](https://football-card.pages.dev)

---

## Gameplay & Mechanics

- **100-Player TCG Roster:** 26 Attackers (`ATT`), 32 Midfielders (`MID`), 28 Defenders (`DEF`), and 14 Goalkeepers (`GK`), styled in **Icon Gold** (`92+` OVR), **Star Emerald** (`89–91` OVR), and **Pro** tiers with tailored SVG jerseys and optional TheSportsDB player cutouts.
- **Pokémon TCG-Style Tabletop (5-a-Side):** Each side fields **1 Active Footballer** on the pitch, **3 Bench Players** ready to sub in, and **1 Goalkeeper** guarding the net. First to **3 Goals** wins.
- **Tactical 3-Dice Pool + Re-Roll:**
  - Start each turn by rolling **3 physical 3D dice**.
  - Tap any dice to **LOCK** them, then take **1 free Re-Roll** on the rest—or play immediately.
  - **Doubles** grant **+2 Crit** power; **Triples** grant **+4**!
- **Card Moves, Substitutions & Shields:**
  - **Active Card Moves:** Every card has a **1-Die Quick Move** and a **2-Die Signature Move** tailored to its role:
    - `ATT`: *Drive / Finish* (advance or shoot in Box) & *Power Strike* (2-die shot from Box or Midfield).
    - `MID`: *Through Ball* (advance + arm `+2` Assist) & *Playmaker Blitz* (advance/shoot + drain opponent stamina).
    - `DEF`: *Crunch Tackle* (push ball back + drain stamina) & *Iron Wall* (push ball back + `+3` Defense Shield).
  - **Bench Substitutions:** Tap any ready Bench card to sub them into the Active Spot (costs your lowest die, or free if your Active player is exhausted). Benched players recover `+1` stamina each turn.
  - **Bank Shield:** End your turn early to convert any unspent dice into `+1` Defense Shield per die.
- **3D Dice Showdowns:** Outfield duels and Shots vs the Goalkeeper resolve with live head-to-head dice clashes, lunge animations, and synthesized dice-rattle & stadium Web Audio SFX.
- **Play vs AI or 2-Player Local:** Challenge **Club / Pro / Legend AI** or play pass-and-play **2P Local** with a handoff screen.

---

## Phone-First Design

- Built as a **single-screen portrait tabletop** (zero scrolling required during matches) with thumb-friendly Bench cards, Active Moves, and 3D Dice Tray.
- Cleanly centers as an arcade tabletop on tablets and desktops.
- Zero external JS dependencies; single self-contained [index.html](index.html) hosted on Cloudflare Pages ([football-card.pages.dev](https://football-card.pages.dev)).

---

## Run Locally

Open `index.html` directly, or run a local server for TheSportsDB player cutouts:

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.
