# DICEBOUND: Ember Road — Playable Prototype

> **Play:** https://quannq00590.github.io/dicebound-ember-road-demo/
>
> A casual **linear dice RPG** prototype: roll two dice, move up a 60-node road, resolve node events, collect gear and dice, upgrade them, and beat the chapter boss.

---

## How to play

1. Open the play link on mobile or desktop.
2. Tap **PLAY** (costs 5 Energy).
3. Tap **ROLL** — two dice are rolled; the hero moves the **sum (2–12)**.
4. Resolve the node: battle, treasure, campfire, shop, dice shrine, or mystery.
5. Reach **Node 59** and defeat the boss to clear the stage.
6. Use Gold/Gems for **Gear Gacha** and **Dice Gacha**, and Gold/duplicates to upgrade.
7. Progress saves automatically in your browser (`localStorage`).

### Controls

| Action | How |
|---|---|
| Move | **ROLL** button |
| Speed up battle | `x2` |
| Skip battle animation | `SKIP` |
| Choose exact steps | Fill the **Fate** bar, then tap **Loaded Die** |
| Auto-roll | `AUTO` |
| Switch screens | Bottom nav: Home / Gear / Dice / Shop / Gacha |
| Daily quests | 📜 icon in the top bar |
| Settings | ⚙️ icon in the top bar |

**Tip:** stronger gear = less HP lost = more stars. 3 stars requires finishing above 80% HP.

---

## Features in this build

- **60-node upward road**, mini-boss gate at node 30, chapter boss at node 59.
- **3 chapters × 5 stages**.
- **2 dice equipped**, 16 dice types, 6 rarities; each die has its own on-roll or combat effect.
- **8 gear slots** in two columns: weapon, armor, gloves, ring / shield, necklace, belt, boots.
- **6 gear rarities**, Lv 20 upgrades, passives, inventory, best-equip, salvage.
- **Two gachas**: Gear Gacha and Dice Gacha, each with pity.
- Node events: monster, elite, resource, chest, campfire, shop, dice shrine, mystery.
- Loaded Die / Fate: spend 4 charges to choose 1–6 steps.
- Hero level, XP, daily quests, star chests, energy regen, auto-save.
- Battle speed x1/x2/SKIP, ultimate, critical hits, Last Stand (no fail).

---

## Notes

- This is a **prototype**, not a commercial release.
- Art assets are **temporary placeholders** used for internal layout/UX testing. They will be replaced with original DICEBOUND art before any commercial release.
- Save data is local to each browser. Clearing site data resets progress.
- Tested at 430×840; also works at 360×640 and desktop.
- No backend, no accounts, no ads, no IAP.

---

## Tech

- Single-file `index.html` (HTML + CSS + JS), no build step.
- Static assets in `assets/`.
- Deployed with GitHub Pages from the `main` branch.

---

## Feedback

Open an issue or send a message with:
- device/browser,
- stage/node,
- what you expected vs what happened.
