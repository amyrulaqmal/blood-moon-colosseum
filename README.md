# Blood-Moon Colosseum - 3D Procedural Spell VFX & Boss Arena

A *Black Clover*-inspired **3D real-time VFX & anime boss-battle showcase** built with **Three.js (WebGL2)** and **Web Audio API**. Every 3D character, shader, spell effect, combat system, and sound effect is generated **100% procedurally inside a single self-contained `index.html` file** - zero external models or audio assets.

**Live Demo:** *(Paste your Cloudflare Pages URL here after Step 3)*

---

## Key Features
- **20 Procedural Elemental Spells:** Fire, Lightning, Ice, Arcane/Void, Earth, Wind, and Holy spells with dynamic elemental aura sync (wing, ground rune, 5-leaf grimoire, and Blood Moon halo).
- **Signature Ultimates (`Q`, `E`, `R`):** *Black Divider*, *Black Meteorite*, and *Mana Zone: Abyssal Cataclysm*.
- **Black Clover Arts (`U`, `Z`, `G`, `V`, `T`):** *Devil Union* (12s twin-wing transformation), *Zetten* (hold-to-charge shockwave), *Heart Kingdom Rune Array*, *Spirit Companion*, *Saint Stage* (10s radiant auto-purify), and passive *Ki Sensing*.
- **Boss Mechanics:** Phase 2 Enrage at 50% HP with retaliatory slash waves, **Perfect Parry (`F`)**, **Posture Bar & `GUARD BROKEN!` stagger** (2x guaranteed crits + 3D shattering glass), continuous DoT HP drain, and slow-mo Boss KO finisher cam.
- **3 Switchable 3D Arenas:** *Blood-Moon Colosseum*, *Arcane Sanctuary* (floating crystals + GLSL aurora), and *Volcanic Caldera* (rising lava embers + magma fissures), synced to the HUD theme.
- **100% Synthesized Web Audio:** Procedural dark ambient BGM, boss roar, rank-up fanfares (`S` / `SSS`), metallic parry clang, glass shatter, and Zetten charge hum.
- **Built-in 60 FPS Clip Recorder:** One-click `.webm` video capture directly from the WebGL canvas.

---

## Controls
| Key | Action |
|:---|:---|
| `1` - `0` | Cast Elemental Spells |
| `Space` | Recast Active Spell |
| `Q` / `E` / `R` | Black Divider / Black Meteorite / Mana Zone |
| `F` | Anti-Magic Shield (Perfect Parry Phase 2 waves) |
| `U` / `T` | Devil Union (12s) / Saint Stage (10s) |
| Hold `Z` | Charge & Release Zetten (75%+ = Instant Guard Break) |
| `G` / `V` | Heart Kingdom Rune Array / Toggle Spirit Companion |
| `I` / `M` | Replay Boss Intro / Mage Intro |
| `H` | Hide / Show HUD |
| Left-Click Floor | Aim & Cast at Target Location |

---

## Run Locally
Run `npx serve .` in this folder, then open `http://localhost:3000` in your browser.