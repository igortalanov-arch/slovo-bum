# Slovobum — Playgama Sandbox Publication Package (v1.22)

Everything below is verified directly against `/home/user/slovo-bum-1.22.zip`, `/home/user/slovo-bum-1.22/slovobum-1.22.html`, and `/home/user/slovo-bum-1.22/playgama-bridge-config.json`.

---

## 1. Upload Bundle & Configuration

| Item | Path | Size | Contents / Notes |
| --- | --- | --- | --- |
| **Game ZIP archive** | `/home/user/slovo-bum-1.22.zip` | `1,399,947 B` (`1.34 MB`) | `index.html` (`3,394,327 B`, v1.22) + `playgama-bridge-config.json` (`1,307 B`) |
| **Standalone HTML** | `/home/user/slovo-bum-1.22/slovobum-1.22.html` | `3,394,327 B` | Single-file WebGL2 + Cannon-ES physics game |
| **Bridge config** | `/home/user/slovo-bum-1.22/playgama-bridge-config.json` | `1,307 B` | Playgama Bridge ads (`game_over`, `level_completed`, `brake_30s`, `reveal_letter`, `extra_throws`, `main_menu`, `level_select`, `pause`) + SaaS leaderboards |

### SaaS Leaderboards Configured (`playgama-bridge-config.json`)
- `sb_len_4` (**Main** — 4-letter words)
- `sb_len_5` (5-letter words)
- `sb_len_6` (6-letter words)
- `sb_ai_easy` (Versus AI · Easy)
- `sb_ai_normal` (Versus AI · Medium)
- `sb_ai_hard` (Versus AI · Hard)
- `sb_hotseat` (Hot-seat · Two players, one screen)

---

## 2. Playgama Form Fields (Copy-Paste Ready · English)

### Basic Info
- **Title:** `Slovobum` *(in-app header/build badge: `Slovobum 1.22`)*
- **Developer / Author:** `Igor Talanov`
- **Primary Category / Genre:** `Puzzle` (Secondary tags: `Arcade`, `Word`, `3D`, `Physics`, `Board`)
- **Supported Languages:** `English (en)`, `Russian (ru)` *(instant in-game `RU`/`EN` toggle)*
- **Target Platforms / Orientations:** Desktop (Mouse + Keyboard), Mobile & Tablet Touch (`Landscape` + `Portrait` responsive WebGL2)
- **Age Rating:** `0+` / `Everyone` (family-friendly physics word puzzle, no violence)

### Short Description / Tagline
> Aim, knock spinning 3D letter cans off clockwork contraptions, and solve hidden words from clever riddles across solo campaigns, AI duels, and two-player hot-seat!

### Full Description (Store Page)
> **Slovobum** blends tactile 3D physics carnival-style ball tossing with Wordle-inspired deduction in a warm candlelit workshop.
>
> Read the riddle above the felt table, pull back the yellow ball on the brass launcher, drag your golden aim line onto the moving target, and release! Knocked cans drop onto magnetic table slots and turn **green** (exact letter in place), **yellow** (letter belongs in the word — promotes automatically when its turn arrives), or **gray** (not in the word). Watch for the single golden **★ Star Can** on every structure to reveal the next unsolved letter in order!
>
> **5 Kinetic 3D Structures:**
> - **01 · Horizontal Turbopress** (14 cans · 4-letter words) — three counter-rotating carousel tiers.
> - **02 · Ferris Orbital Twins** (16 cans · 5-letter words) — twin vertical Ferris wheels in opposing motion.
> - **03 · Astrolabe Tourbillon** (18 cans · 6-letter words) — concentric gimbal rings orbiting in 3D space.
> - **04 · Armillary Atom** (18 cans · 5-letter words) — intersecting orbital tracks and central ring.
> - **05 · Harmonic Wave Harp** (20 cans · 6-letter words) — swaying pendulum columns across a brass frame.
>
> **3 Modes & 5-Game Crown Series:**
> - **Campaign:** Clear brisk 5-word series on each structure, earn up to 3 stars per arena, and unlock **Crown Tiers I–V** (*Iron* through *Diamond* · *Grand Wordmaster*).
> - **Play vs AI (Easy / Medium / Hard):** Face an AI opponent with its own separate hidden word and riddle — first to reveal all letters wins the round!
> - **Hot-seat (Two Players · One Screen):** Pass-and-play duels with individual throw pools and an equalizing final throw rule.
>
> **Boosters & Global Hall of Fame:**
> Use **Brake (30s)** to freeze moving contraptions, **Reveal letter** in Campaign & AI modes, or **Extra throws** when you're one letter away, and climb 7 Playgama Hall of Fame leaderboards ranked by throws, speed, and repeat-letter mastery.

### Controls

**Desktop (Mouse & Keyboard):**
- **Aim & Launch:** Press and hold left mouse button on the loaded yellow ball, drag the golden aim line toward a can, and release to fire. *(Cancel a pull by releasing back on the ball.)*
- **Orbit Camera:** Click and drag anywhere on the felt table or background.
- **Zoom Camera:** Mouse wheel up/down.
- **Quick Fire / Menu Confirm:** `Space` or `Enter`.

**Mobile & Tablet (Touch):**
- **Aim & Launch:** Touch and hold the yellow ball on the launcher, drag the aim line to the target can, and lift your finger to shoot.
- **Orbit Camera:** One-finger drag on the table or background.
- **Zoom Camera:** Two-finger pinch in/out.

### Tags (Recommended for Playgama)
`word`, `puzzle`, `arcade`, `physics`, `3d`, `wordle`, `brain`, `1v1`, `local-multiplayer`, `casual`, `riddles`, `skill`

### FAQ (Optional Playgama Listing Block)
- **Q: How do knocked cans reveal letters in the word?**
  - **A:** Every knocked can settles on a magnetic table slot: **Green** means the right letter in the exact spot, **Yellow** means the letter appears in the word (and auto-reveals when its position becomes next), and **Gray** means the letter is not in the word.
- **Q: What does the golden ★ Star Can do?**
  - **A:** Each arena holds one golden ★ Star Can. Knocking it down unlocks the next unsolved letter of your word in order.
- **Q: How do Campaign series and Crowns work?**
  - **A:** Every mode plays a 5-word arena series. Solving 2+ words clears the arena; solving all 5 awards 3 stars and upgrades your Crown Trophy from Tier I (Iron) up to Tier V (Diamond).
- **Q: Can I switch between English and Russian?**
  - **A:** Yes! Tap the `RU` / `EN` button in the top bar at any time to switch language and load localized 300-word riddle banks.

---

## 3. Covers & Icon (`/home/user/slovo-bum-1.22/covers/`)

All assets rendered directly from live WebGL2 in-game scenes using the embedded `Golos` font (`SLOVOBUM` white + amber-gold brand mark) with zero HUD clutter and verified visually via `read_file`:

| Playgama Slot | Exact Size | PNG Path (`<= 10 MB`) | JPEG Alternative (`<= 10 MB`) |
| --- | --- | --- | --- |
| **Landscape Cover (16:9)** | `1920 × 1080` | `covers/cover-landscape-1920x1080.png` (`2,112,204 B`) | `covers/cover-landscape-1920x1080.jpg` (`379,317 B`) |
| **Portrait Cover (9:16)** | `1080 × 1920` | `covers/cover-portrait-1080x1920.png` (`1,807,813 B`) | `covers/cover-portrait-1080x1920.jpg` (`288,475 B`) |
| **Square Cover (1:1)** | `800 × 800` | `covers/cover-square-800x800.png` (`681,439 B`) | `covers/cover-square-800x800.jpg` (`141,707 B`) |
| **Game Icon (1:1)** | `512 × 512` | `covers/icon-512x512.png` (`321,161 B`) | `covers/icon-512x512.jpg` (`73,061 B`) |

---

## 4. English Screenshots (`/home/user/slovo-bum-1.22/screenshots/`)

Every screenshot is clean English UI, live WebGL2 rendered, `<= 3.46 MB` PNG, and verified visually:

### Desktop (`1920 × 1080`) — `screenshots/desktop-1920x1080/`
1. `01-desktop-gameplay-turbopress.png` — Campaign · `01 Horizontal Turbopress`, active aim line + reticle, knocked `H` can on felt magnet slot.
2. `02-desktop-gameplay-vs-ai.png` — Play vs AI · `04 Armillary Atom`, active duel progress (`G` green + `A` yellow vs AI `B` green), knocked cans in slots, active aim trajectory.
3. `03-desktop-menu-main.png` — Main Menu with live animated 3D workshop arena backdrop.

### Mobile Portrait (`1080 × 1920`) — `screenshots/mobile-portrait-1080x1920/`
1. `01-mobile-gameplay-ferris.png` — Portrait gameplay on `02 Ferris Orbital Twins`, active aim line + reticle near golden ★ Star Can.
2. `02-mobile-gameplay-wave-harp.png` — Portrait gameplay on `05 Harmonic Wave Harp`, green solved tiles (`HE`), active aim trajectory.
3. `03-mobile-menu-arenas.png` — Mobile Campaign arena cards (`01` with 3 stars + `02` diagram).

### Tablet (`2048 × 1536`) — `screenshots/tablet-2048x1536/`
1. `01-tablet-gameplay-astrolabe.png` — Campaign · `03 Astrolabe Tourbillon`, yellow/gray letter clues + 7 knocked cans lined in table slots + active aim line.
2. `02-tablet-gameplay-vs-ai.png` — Play vs AI · `04 Armillary Atom`, revealed green/yellow tiles, knocked ★ & letter cans, active aim trajectory, and `★ Reveal letter #1` booster.
3. `03-tablet-hotseat-setup.png` — Hot-seat two-player setup + 4 arena diagrams visible.

### Menus & Progression (`1920 × 1080`) — `screenshots/menus/`
1. `menu-01-main.png` — English main menu over live 3D arena.
2. `menu-02-arenas-campaign.png` — All 5 Campaign arenas (`01`–`05`) with star ratings & diagrams.
3. `menu-03-arenas-vs-ai.png` — Versus AI difficulty selector (`Easy` / `Medium` / `Hard`) + arena grid.
4. `menu-04-hotseat-setup.png` — Hot-seat setup & 5 arenas.
5. `menu-05-how-to-play.png` — Interactive English rules & colored can guide.
6. `menu-06-hall-of-fame.png` — Populated Hall of Fame (`Your Crown Degrees: 9 · Arena Master`, `Gold` & `Silver` scorecards with formula breakdown).
