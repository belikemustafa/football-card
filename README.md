# Pitch Clash — Football TCG & Dice Card Game

A phone-first tactical football trading card game set in a floodlit stadium arena, featuring **174 modern stars and all-time legends** across two modes: **Stat Clash** (7–10 card attribute showdowns with active TCG abilities) and **Dice Match** (3D dice, Gold 6 momentum, and Super Sub bench tactics).

**Live App:** [https://football-card.pages.dev](https://football-card.pages.dev)

---

## Game Modes

### 1. Stat Clash (Single-Use Tactical TCG · Default 10 Rounds)
- **Custom Rounds & Equal Random Hands:** Defaults to **10 Rounds** with equal 10-card hands, and lets you choose **5, 7, 10, 12, or 15 rounds** (plus starting hand size `7–10`) in Match Setup.
- **Draw Random Card (Play or Keep!):** Once per round, tap **Draw Card** to pull a fresh random footballer from the unused 174-player deck — play them immediately if they fit the round's attribute, or select another card from your hand and **keep the drawn card in your deck** for future rounds!
- **Single-Use Resource Management:** After every clash, **both played cards leave your hand** and cannot be replayed (loser's card is stamped **BENCHED**; winner scores **+1 Point**). No spamming one card — save your heavy hitters for favorable attributes or sacrifice a weak card on tough rounds.
- **Position Type Wheel (+3):** Just like Pokémon TCG Weakness — `ATT` beats `MID`, `MID` beats `DEF`, and `DEF` beats `ATT` for a `+3` matchup edge.
- **6 Active TCG Abilities:**
  - **Stopper** (`DEF`) — Cancels the rival card's ability completely.
  - **Playmaker** (`MID` / `ATT`) — Even on a loss, recovers your **highest-OVR spent card** back into your hand for a second use.
  - **Finisher** (`ATT`) — Winning applies a `-4` debuff to the rival's next round card.
  - **Engine** (`MID`) — Gains `+4` comeback power whenever you trail in points.
  - **Speedster / Overlap Run** — Gains `+5` when matched against a `DEF` card.
  - **Captain Aura** (`94+ Icons`) — Wins ties and buffs your next round's card by `+3`.
- **Win Condition:** After all rounds, **most Points (Rounds Won) wins** — ties draw fresh **Sudden Death** tiebreaker cards!

### 2. Dice Match (3D Dice TCG · First to 3 Goals)
- **Pokémon TCG-Style Tabletop:** Field **1 Active Footballer**, **3 Bench Players**, and **1 Goalkeeper**. First to **3 Goals** wins.
- **Roll 3 Tactical 3D Dice:** Tap dice to **LOCK** and take **1 free Re-Roll** on unlocked dice. Rolling a **Gold 6** adds `+1` momentum, **Doubles** add `+2 Crit`, and **Triples** add `+4`.
- **Super Sub (+2), Card Moves & Shields:** Spend dice on your Active card's **1-Die Quick Move** or **2-Die Signature Move**, tap a Bench player to bring on a **Super Sub (+2 on their next duel/shot)**, or bank unspent dice as Defense Shields.

---

## Roster & Visual Craft

- **174 Footballers:** 54 Attackers, 56 Midfielders, 44 Defenders, and 20 Goalkeepers spanning all-time legends (Pelé, Maradona, Cruyff, Puskás, Eusébio, George Best, van Basten, Matthäus, Gullit, Maldini, Baresi, Yashin, Buffon, Schmeichel, Kahn…) and modern stars (Mbappé, Haaland, Yamal, Bellingham, Rodri, Vinícius Jr., Saliba, Isak, Kvaratskhelia, Gyökeres…).
- **Detailed Collectible Cards & Stadium Atmosphere:** Floodlit grass pitch with dual spotlight beams, ornate Icon Gold (`92+`), Star Emerald (`89–91`), and Pro Gunmetal foil bezels, custom patterned kits with high-contrast numbers, 3D card flips, crimson `BENCHED` knockout stamps, synthesized crowd-roar swells, and zero external JS dependencies inside a single self-contained [index.html](index.html).
- **Play vs AI or 2-Player Local:** Challenge **Club / Pro / Legend AI** or play pass-and-play **2P Local** with a handoff screen.

---

## Run Locally

Open `index.html` directly, or start a local server for TheSportsDB player cutouts:

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.
