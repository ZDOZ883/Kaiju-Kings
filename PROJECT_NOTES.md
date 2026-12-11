# Kaiju Kings — Project Notes

A private, family-only Godzilla-universe hero-collector game (Marvel Future Fight style) made for the owner's son. Not distributed.

## Where it lives
- **Play link (for the son):** https://zdoz883.github.io/Kaiju-Kings/ (GitHub Pages, repo `ZDOZ883/Kaiju-Kings`, branch `main`, file `index.html`)
- **Claude artifact (owner only):** https://claude.ai/artifact/2QoMWsyxcrfcS2kc8TgKbW
- **Single file:** the whole game is one self-contained HTML file (`kaiju_kings.html` / `index.html`), about 700 KB, vanilla JS + canvas. Its only outside resources are the Google Fonts (Dela Gothic One, Zen Kaku Gothic New) and JSZip from cdnjs (for importing picture zips).
- **Updating the game:** edit the file, test it, then publish to the artifact and push to the GitHub repo. Also send the owner the updated `.html` file.

## Content (as of 2026-11-29)
- **Monsters:** 149 playable (incl. secret bosses Monster Zero and Dagon), about 38 minion types, 19 campaign chapters, plus Hard mode.
- **Franchises:** Toho (Showa / Heisei / Millennium / Reiwa / anime), the MonsterVerse and Monarch Titans, GigaBash (all 15 original titans), Gamera, Ultraman Zero and Belial.
- **Custom kaiju** (labeled "Custom · 2026", the owner's own designs, art built into the file):
  - The elemental animals: Basaltor, Tempestra, Corallus, Scrapjaw, Aegisaur, Omnivora, Infernox, Glaciursa, Voltfang, Verdantusk, Tidemaw, Pyrowl, Stormroc, Magmaback, Titan Rex, Tyrant King.
  - Also Atlas Mender, Stellaray, Viperon, Bloomcannon, **King Ghidozilla** (a three-headed Godzilla) and **Aleihtc** (a magma spider).
  - Internal ids that differ from the display names: emberwing = Pyrowl, thunderwing = Stormroc.

### Chapters
| Code | Chapter |
|---|---|
| 1–5 | Toho eras |
| W | Wild Frontier |
| 5 | Titans Rising |
| C | Kaiju Uprising |
| E | Elemental Wilds |
| S | Showa Side Stories |
| G | GigaBash |
| L | Lost Legends |
| M | Monarch Files |
| K | Gamera |
| F | Final Wars Gauntlet |
| H | Hollow Earth Expedition |
| R | Rebirth of Mothra |
| D | Heisei Meltdown |
| P | Singular Point |
| T | King of the Monsters Tournament |

### Other modes
Boss Raid, World Boss, Weekly Events, Survival, Trial of Kings, **Rival Invasions** (a roaming boss hits a cleared stage for 8 hours), and **Protect missions** (a stage with `{protect:'egg'|'city'|'base'|'temple'|'lab'|'shelter'|'junior'|'ship'|'factory'}`).

### Progression
- Levels, stars up to 7★, G-Core gear, Tier 2 and Tier 3.
- **Shards:** from stage drops, Hard-only drops (`HARDDROP`), and the Shard Exchange (2 spare shards from 7★ monsters = 1 shard of any monster).

## Data model (inside the HTML)
- **`HL` monster entries:** `[id, name, jp, era, element(atomic|bio|mech|cosmic), role(tank|brawler|blaster|support), rarity(3-5), src(summon|farm|boss), [basic, skill, ult]]`
- **`SIG`:** `id → [passiveType, name]`. The passive descriptions are in `SIGD`.
- **`BIO`:** `id → kid-friendly bio`. Every monster and minion has one.
- **`CH` chapters:** `{n, era, base, k?, a, code, req, st:[[stageName, waves, dropId, {protect?, bm?}]]}`
  - A `!` in front of an id in a wave marks a boss.
  - `k` is the chapter's enemy difficulty.
  - `bm` is a per-stage boss multiplier.
- **`CHORDER`:** the order chapters are shown in.
- **`TEAMUPS`:** team-up bonuses, capped at +20%.
- **Balance knobs:**
  - `TUNE` (`id → [atkMult, hpMult]`) for playable stats.
  - `BOSSTUNE` (`id → mult`) for boss-only softening.
  - `ROLE` for role base stats.
- **Pictures:**
  - `CUSTART` / `WILDART`: built-in JPEG art for custom and original creatures.
  - User-imported pictures go in IndexedDB (`kaiju_kings` → `kv` → `art`). They're matched by file name = monster id (with aliases).
- **Saves:**
  - Game state is in localStorage `kaiju_kings_v1`.
  - Restore points are in `kaiju_kings_rp`.
  - Save codes start with `KK2.`, followed by base64.
- **Test hooks:** `window.KK` has `S`, `G`, `A`, `HD`, `CH`, `startStage`, `startBattle`, `stLvl`, `sim(limitSeconds)` (fast-forwards a battle), `heroStats` and `BT`.

## Balance rules the owner asked for
- **Lore first:** the mightiest Godzillas (Earth, Ultima, Burning, Shin, Final Wars, Minus One) should lead the rankings. Custom kaiju sit a step below the top Godzillas.
- **Keep it fair:** a tank + damage + support team wins hard fights about 99% of the time. A team with no tank is risky. Triple-tank teams are slowed by the enrage timer (after 100 s, enemies hit harder).
- **No walls:** every new stage must be winnable by a starter team at the right level. Chapter finales should win about 50% of the time.
- **Testing:** use Playwright with `/usr/bin/google-chrome` and the `KK.sim()` fast-forward. The owner dislikes long waits, so keep test runs short.

## Pictures workflow
- The owner sends sprite sheets.
- Cut each monster into a 480×640 tile, named `<id>.png`.
- Remove the grid background and anything that isn't the monster (other monsters, jets, tanks, text, explosions). Put the monster on a plain navy background (24,40,84).
- **Owner's custom designs:** build their art into the file (`CUSTART`).
- **Toho / Legendary / GigaBash / Gamera / Ultraman designs:** never build the art into the file. Send them as a zip for the in-game **Roster → Add pictures**.

## UX notes
- **Devices:** the game supports phones (portrait and landscape) and iPads.
- **Performance:** battles are capped at 60 fps. Settings has a battery saver (High-detail graphics off = 30 fps).
- **Parental reset:** Start over is under Settings → Parent options, behind a multiplication check.
- **Scrolling:** the scroll position is kept after upgrades, re-renders, battles and tab switches.

## Endgame (added 2026-12-03)
- **Where:** an **ENDGAME** button in the **Modes** tab. It unlocks after 40 cleared stages or the first Tier-3 monster.
- **Modes:**
  - **Endless Tower:** floors get steeper as you climb. A maxed team hits a wall around floor 90–100.
  - **Nightmare:** every Hard stage, plus 55 levels, with a twist per stage. 3 stars = win, no knockouts, under 1:30.
  - **Weekly Gauntlet:** 10 boss fights, no healing, a new lineup each week.
  - **Boss Rush:** every chapter finale boss in a row, timed.
  - **Draft:** pick 3 of 6 random monsters at Lv 55, 6★, and win 5 fights in a row.
  - **Secret bosses:** Monster Zero unlocks at Tower floor 30. Dagon unlocks at 40 Nightmare stars or after a Boss Rush win.
- **Challenge modifiers:** no tanks, 4★ and below, fast foes, lone kaiju. Each adds +25% rewards.
- **Progression:**
  - **Awakening (Tier 4):** +15% stats, ultimates charge 20% faster, a golden aura. Costs 12 Awakening Stones and 250k gold.
  - **Mastery:** +0.1% stats per level, level = floor(sqrt(wins ÷ 2)), no cap.
- **Records & titles:** endgame records, fastest stage clears and selectable titles.
- **State:** `S.end`, `S.awk`, `S.stones`, `S.mast`, `S.mods`, `S.title`, `S.rec.fast`.
- **Difficulty knobs:** set in `startTower`, `startNightmare`, `startGauntlet`, `startRush`, `startSecret` and `startDraftFloor`:
  - `lvl`: enemy level
  - `fk`: health and attack multiplier
  - `ak`: extra attack multiplier
  - `bossK`: extra boss health multiplier
- **Tuned so a maxed team:** reaches about 7–9 of 10 Gauntlet fights, wins Boss Rush about 2 in 3, wins Monster Zero about 1 in 3, Dagon about 3 in 4, and the hardest Nightmare stage about 1 in 3.

## Navigation (updated 2026-12-03)
- **Bottom tabs:** Base · Campaign · Modes · Summon · Roster.
- **Campaign:** the "All chapters" picker groups chapters in `CHG`, ordered easiest first within each group:
  - Main Story
  - Toho Side Stories
  - MonsterVerse
  - Crossovers
  - Originals
  - Champions
- **CHORDER:** built from `CHG`.
- **Continue:** goes to the next unlocked Main Story stage first, then the easiest unlocked side chapter.
- **Modes tab:** the invasion banner, World Boss, Weekly Event, Boss Raid, Survival, a Trial of Kings note, and the Endgame entry. The sub-view is stored in `S.mtab`.

## Ideas not built yet
- **New monster:** Dagon (MonsterVerse Godzilla ancestor killed by MUTO Prime) with an "Ancient Rivals" stage.
- **Modes:** star ratings per stage, Kaiju vs Kaiju arena, boss rush, two-player mode.
- **Features:** Create-a-Kaiju, Fusion Lab, evolution, expeditions, offline mode (service worker), play-time reminder.
- **Pictures:** apply the clean cutout treatment to older picture sets and to King Ghidozilla.

## Gear (added Dec 2026)
- 4 slots: Fang (ATK), Hide (HP), Plate (DEF), Core (crit / crit dmg / ult charge / lifesteal / speed). Data: `GSLOT`, `GSTAT`.
- 7 rarities `GR`: Common, Uncommon, Rare, Epic, Legendary, Mythic (il≥80), Titan (il≥120). Multipliers `GRM`, sub-stat counts `GSUBN`.
- Gear level max = rarity×3 (`GMAXP`). Cost `gUpCost`: ✧ Kaiju Alloy (`S.dust`) + gold; every 5th level also ◆ Titan Ore (`S.ore`).
- Drops: Tower, Nightmare, Gauntlet, Boss Rush, Secret bosses, Draft (in `endFinish`); Hard stages 15%, raids 35%. Bag cap 200, auto-salvage.
- Endgame tuned around a geared team (4× Legendary il100 Lv15 on the party): Tower wall ~100+, Boss Rush/Dagon ~2/3, Monster Zero & top Nightmare ~1/3. Ungeared maxed team walls ~Tower 50 and loses the rest.
  Values: Tower `TWK=1.9` extra foe scaling ramping to floor 40; Gauntlet fk3.4/ak2.2; Rush fk2.5/ak2; Secret fk2.7/ak2.0 (Dagon) 1.9; Nightmare fk3.7/ak2.3.
- One-time "What's new" screen: `whatsNew()`, flag `S.wn` = `WN` ('gear1'). Bump `WN` and rewrite the content for the next announcement.

## Holiday Havoc (seasonal, added Dec 2026)
- Chapter `CH[XC]` (`xmas:true`, code `X`, base 40, k 1.35, open). Shown only when `xmasOn()` (Dec 1 – Jan 6, or Parent options → "Keep it open all year" = `S.xmasAll`). `xGroup()` adds/removes the "🎄 Holiday Special" group in `CHG`; excluded from `CHORDER`/`nextStage`.
- 7 festive heroes (`farm`): x_godzilla, x_kong, x_junior, x_ghidorah, x_mecha, x_gigan, x_destoroyah. Without their own picture they borrow the base design (`XBASE`) with a 🎄 badge on cards and a drawn Santa hat in battle.
- Presents `S.pres` from every holiday win (`grant`); Holiday Shop `xshopM`/`xbuy` (festive shards, gear box Epic+ il100/120, Alloy, Ore, crystals).
- Snow (`drawSnow`), Jingle Bells track (`SONGS.xmas`, public domain), new wards `tree` and `gifts`.
- Entry points: Home banner `xBanner()`, Modes → SEASONAL card, one-time announcement `xmasNew()` (`S.wnx`='xmas1').
- Pictures pack: holiday_pictures.zip (licensed designs, not embedded).

## Shipped pictures (Dec 2026)
- 162 pictures ship with the site in `pics/` as 360×480 WebP (~2.4 MB total). `PICMAP` (id → file name) is in index.html, built with the game's own `matchIds`.
- At startup the game probes `pics/`; if reachable it fills `SHIP`. Priority: your own Add pictures (`ART`) → shipped (`SHIP`) → built-in art (`SPRURL`). `pic(id)` returns the winner.
- The single downloaded HTML file has no `pics/` folder, so it falls back to built-in art and Add pictures.
- To add or replace a shipped picture: put `<name>.webp` in `pics/` and add the id to `PICMAP`.
