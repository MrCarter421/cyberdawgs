# CYBERDAWGS

A web-based tactical bullet-hell roguelite. Top-down, single-file, runs in any modern browser. Built with Pixi.js v7.

> A reimagining of the 1996 Activision shooter, with squad-coordinated AI inspired by F.E.A.R., procedurally generated maps, and a Frutiger Aero / Y2K cyber visual aesthetic.

**▶ [Play in browser](https://MrCarter421.github.io/cyberdawgs/)

---

## Controls

**Desktop**
- `WASD` — move
- `Space` or `Left Click` — fire
- `Q` — reload (guns also reload automatically when empty)
- `E`, `1` / `2` or mouse wheel — switch between your two guns (touch: the `SWAP` button)
- `G` — toggle debug overlay (drone behavior labels, A* paths, cover slots, dead zones)
- `R` — restart current mission

**Mobile**
- Drag anywhere on the left half to spawn a virtual joystick
- Hold the magenta `FIRE` button (bottom-right) to shoot

---

## What's in here

- **Tactical squad AI** — drones use cover, peek-and-shoot, suppressive fire, and flanking maneuvers. A central squad coordinator assigns roles (HOLD / SUPPRESS / FLANK) every 0.35s and drones execute them with A* pathfinding and a per-unit FSM (`PATROL → ALERT → MOVE_TO_COVER → COVER → SEARCH`).
- **Callouts** — drones broadcast intent (`TARGET SPOTTED`, `FLANKING`, `MAN DOWN`) on state transitions, F.E.A.R.-style.
- **Procgen levels** — BSP partition → rooms → corridors → interior cover blocks. New seed every mission.
- **Mission loop** — play → score tally → black-market shop → deploy. Difficulty scales 15% per mission.
- **Loadout** — 4 weapons (PROTOTYPE pistol, AERO-9 SMG, SCATTER shotgun, ION LANCE plasma), 4 upgrade tracks (HP, damage, speed, fire rate), full-heal consumable.
- **Pickups** — health orbs, data chips (+40cr), and rare caches (+200cr).
- **Loadout bay** — opens before mission 1 and from the black market. Pick a one-tap preset kit and deploy, hit **Random everything**, or fine-tune every part below.
- **Pixel sprite editor** — 16×16 sprites for four slots: player, squadmate, drone and turret. Pencil, eraser, fill, colour picker, mirror drawing, editable 16-colour palette, undo, and share codes. Type any word or number as a **seed** to generate a character (same seed, same sprite), or press **Random**. A slot left on "default" keeps the original vector look.
- **Squadmates** — up to two friendly dawgs follow you, shoot what they can see, and draw some enemy fire. If one goes down, stand next to it to revive it.
- **Gun builder** — pick a starting gun before mission 1. In the black market you can buy a second gun or replace one you carry; you hold up to two and switch between them, each keeping its own ammo. Every gun core trades something:

  | Core | Strength | Weakness |
  |---|---|---|
  | PROTOTYPE bolt | accurate, big magazine | no special effect |
  | AERO-9 needles | highest fire rate | wide spread, long reload |
  | SCATTER pellets | huge close-range burst | each pellet weakens with distance |
  | ION LANCE plasma | big hits, wide hitbox | slow shots, small magazine |
  | HORNET rockets | splash damage hits groups | slow reload, hurts you up close |
  | RAILSPIKE | pierces up to 4 targets | slow fire, no spread |
  | RICOCHET discs | bounce off walls 3 times | slow discs, low damage |

  Tuning sliders run from -2 to +2. Heavy caliber hits harder but fires slower; a long barrel is more accurate and reaches further but fires slower; an extended magazine holds more but reloads slower and weighs you down. The bay shows burst and sustained damage, range, magazine, reload and mobility, with arrows against the stock core.
- **Chassis** — Light (+15% speed, −20 HP), Standard, or Heavy (+35 HP, −12% speed).

---

## Deploy to GitHub Pages

The whole game is a single `index.html`. Pixi.js loads from a CDN, no build step.

1. **Create a new public repo** on GitHub. Suggested name: `CyberDawgs` (or `cyberdawgs`).
2. **Upload `index.html`** (and this `README.md`) to the root of the repo.
3. **Enable Pages**:
   - Repo → **Settings** → **Pages** (left sidebar)
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` / folder: `/ (root)`
   - **Save**
4. Wait ~1 minute. Your game will be live at:
   ```
   https://<your-username>.github.io/CyberDawgs/
   ```
5. **Add a link from yuccabucca.com** — anywhere a `<a href="...">PLAY</a>` will work, since GitHub Pages serves over HTTPS and supports CORS-free embedding.

### Optional: embed in an iframe on yuccabucca.com

```html
<iframe
  src="https://<your-username>.github.io/CyberDawgs/"
  style="width:100%;height:100vh;border:0;display:block"
  allow="fullscreen"
  title="CyberDawgs">
</iframe>
```

The game is responsive and uses `position: fixed` with `viewport-fit=cover`, so it'll fill the iframe edge-to-edge.

### Optional: use a custom subdomain

If you want `cyberdawgs.yuccabucca.com` instead of the github.io URL:

1. In your domain registrar (GoDaddy), add a `CNAME` DNS record:
   - **Name/Host**: `cyberdawgs`
   - **Value/Points to**: `<your-username>.github.io`
2. In the repo, create a file at the root named `CNAME` containing exactly:
   ```
   cyberdawgs.yuccabucca.com
   ```
3. In GitHub repo Settings → Pages, enter `cyberdawgs.yuccabucca.com` in the "Custom domain" field and save. Wait for the SSL certificate to provision (a few minutes).

---

## Tech

- **Pixi.js 7.4** (CDN: `cdnjs.cloudflare.com`)
- Vanilla JS, no build step, no bundler
- Uses `ColorMatrixFilter` for the desaturated out-of-sight layer
- Visibility cone via Red Blob's corner-cast algorithm (3 rays per wall corner ±epsilon)
- A* pathfinding capped at 600 nodes per call, repath max once per 0.6s per drone
- HTML/CSS shop overlay (not Pixi) for cleaner styling and click delegation
- Loadout setup and sprites are saved in `localStorage` (`cyberdawgs.setup.v1`, `cyberdawgs.sprites.v1`); credits and upgrades still reset on tab close
- Sprites are palette-indexed 16×16 grids turned into nearest-neighbour Pixi textures and drawn from a per-frame sprite pool

---

## Build by

[yuccabuccA](https://yuccabucca.com) · 2026
