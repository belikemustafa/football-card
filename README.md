# Pitch Clash — Football TCG & Dice Card Game

A phone-first tactical football trading card game featuring **174 modern stars and all-time legends** across two distinct modes: **Stat Clash** (7–10 card attribute battles) and **Dice Match** (3D dice & bench substitutions).

**Live App:** [https://football-card.pages.dev](https://football-card.pages.dev)

---

## Game Modes

### 1. Stat Clash (Attribute Showdown)
- **Equal Random Hands (7–10 Cards):** Both players are dealt the same number of random footballers (`7`, `8`, `9`, `10`, or random `7–10`), each with **6 distinct attributes** (`PAC`, `DRI`, `PAS`, `SHO`, `PHY`, `DEF`) and a unique **TCG Skill** (e.g., *Speedster +3 PAC*, *Sniper +3 SHO*, *Maestro +3 PAS*, *Iron Wall +3 DEF*, or *Clutch Legend* which adds `+2` to all stats and wins ties).
- **Random Attribute Each Round:** Every round spins and locks onto a different attribute (never repeating back-to-back). Both players pick a card from their swipeable hand to present.
- **3D Card Flip & Benching:** Both cards reveal head-to-head. The higher attribute wins—the **winner keeps their card in hand** while the **loser's card gets benched** (viewable anytime in the Benched pile).
- **Most Cards Left Wins:** After all rounds (or if a player runs out of cards), whoever holds the **most cards in hand** wins (level matches go to Sudden Death).

### 2. Dice Match (3D Dice TCG · First to 3 Goals)
- **Pokémon TCG-Style Tabletop:** Field **1 Active Footballer**, **3 Bench Players**, and **1 Goalkeeper**. First to **3 Goals** wins.
- **Roll 3 Tactical 3D Dice:** Tap dice to **LOCK** and take **1 free Re-Roll** on the rest. **Doubles** grant `+2 Crit`; **Triples** grant `+4`.
- **Card Moves, Subs & Shields:** Spend dice on your Active card's **1-Die Quick Move** or **2-Die Signature Move**, tap any Bench card to **Sub In** (uses lowest die), or bank unspent dice as Defense Shields. Beat the Goalkeeper in live dice showdowns to score.

---

## Roster & Features

- **174 Footballers:** 54 Attackers, 56 Midfielders, 44 Defenders, and 20 Goalkeepers spanning all-time legends (Pelé, Maradona, Cruyff, Puskás, Eusébio, George Best, van Basten, Matthäus, Gullit, Maldini, Baresi, Yashin, Buffon, Schmeichel, Kahn…) and modern stars (Mbappé, Haaland, Yamal, Bellingham, Rodri, Vinícius Jr., Saliba, Isak, Kvaratskhelia, Gyökeres…).
- **Play vs AI or 2-Player Local:** Challenge **Club / Pro / Legend AI** or play pass-and-play **2P Local** with a handoff screen.
- **Phone-First Craft:** Built as a single-screen portrait tabletop (cleanly centered on desktop), metallic Icon Gold / Star Emerald / Pro card tiers, 3D card flips & dice tumbles, synthesized Web Audio SFX, and zero external JS dependencies in a single self-contained [index.html](index.html).

---

## Run Locally

Open `index.html` directly, or start a local server for TheSportsDB player cutouts:

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.
