# Digimon Tamagotchi

A browser-based Digimon virtual pet faithful to the classic Digital Monster v-pet mechanics. Raise your Digimon from egg to Mega across 43 species with authentic heart-based stats, an attack meter timing mini-game, and sprites ripped from Digital Monster Color.

## How to Play

1. Open `index.html` in any modern browser (or serve via `python3 -m http.server` for magenta-free sprites)
2. Your egg hatches after a few moments into one of three random Baby Digimon
3. Feed meat (hunger) and vitamins (strength), train to build effort, and keep your Digimon clean and healthy
4. Answer calls promptly to avoid care mistakes — these drive evolution outcomes
5. Battle wild Digimon using the attack meter to gain wins
6. Meet evolution conditions to digivolve through 6 stages: Baby → In-Training → Rookie → Champion → Ultimate → Mega

## Controls

| Button | Action |
|--------|--------|
| MEAT | +0.5 hunger heart, +1G weight |
| VITAMIN | +0.5 strength heart, +2G weight |
| TRAIN | Attack meter mini-game. Builds strength and effort (4 trainings = 1 effort heart) |
| BATTLE | Single-clash fight using the attack meter. Wins count toward evolution |
| LGT OFF/ON | Toggle lights for sleep (restores energy) |
| CURE | Treat sickness (from 99G weight) or injury (from lost battle) |
| CLEAN | Clean up poop — 8 piles and your Digimon gets sick |
| CALL | Answer when your Digimon calls (blinking ! indicator). Missing a call = care mistake |

Tap the **DIGIMON** title to open the settings menu (Digidex, Sound, Dev Mode, New Egg).
Tap the **Digimon's name** to view detailed stats.

## Mechanics (based on Digital Monster X manual)

- **Heart-based stats**: Hunger and Strength hearts scale with evolution stage (2 at Baby, up to 6 at Mega)
- **Effort hearts**: Every 4 training sessions fills 1 effort heart. Key factor for early evolution paths
- **Weight**: Eating adds weight, training/battles shed it. Hitting 99G causes sickness
- **Care mistakes**: Missing calls, letting hunger empty. 20 in one stage = death. Resets on evolution
- **Sickness/Injury**: Separate pools — 20 of either in one stage = death. Untreated for too long = death
- **Type advantages**: Vaccine > Virus > Data > Vaccine (+32 power bonus)
- **Attack meter**: Bouncing needle — stop it on the peak for maximum power in battles and training

## Evolution

43 Digimon across 6 stages with branching paths:

- **3 starting eggs** → Botamon, Punimon, or Poyomon (random)
- **Early stages** (Baby → Rookie): effort hearts + care mistakes determine path
- **Mid stages** (Rookie → Ultimate): effort, care mistakes, and battle wins
- **Late stages** (Ultimate → Mega): wins + care mistakes
- **Secret**: Omegamon Alter-S requires Picolomon path with 20+ wins and zero care mistakes

Good care → stronger evolutions (Greymon, MetalGreymon, BlitzGreymon).
Poor care → weaker paths (Numemon → Vademon → Ebemon).

## Roster (43 species)

| Stage | Digimon |
|-------|---------|
| Baby | Botamon, Punimon, Poyomon |
| In-Training | Koromon, Tsunomon, Tokomon |
| Rookie | Agumon, Gabumon, Patamon, Gazimon |
| Champion | Greymon, Tyrannomon, Meramon, Seadramon, Garurumon, Devimon, Ogremon, Angemon, Leomon, Birdramon, Kabuterimon, Kuwagamon, DarkTyrannomon, Numemon |
| Ultimate | MetalGreymon, SkullGreymon, Andromon, Vademon, Monzaemon, Etemon, MetalTyrannomon, Megadramon, Picolomon |
| Mega | BlitzGreymon, CresGarurumon, Ebemon, Machinedramon, HiAndromon, Darkdramon, BanchoLeomon, Chaosdramon, Millenniumon, Omegamon Alter-S |

## Dev Mode

Toggle via Settings menu. When active:

- **Fast Forward** — skip to next evolution with maxed stats
- **Restore** — revert to the state before dev mode was turned on
- **Full Reset** — wipe everything including Digidex (localStorage.clear)

## Tech

- Single HTML file + 5 PNG sprite sheets (Digital Monster Color V1-V5)
- No dependencies, no build tools, no framework
- Sprites from [The Spriters Resource](https://www.spriters-resource.com/lcd_handhelds/digitalmonstercolor/) (Digital Monster Color)
- Menu icons from [pixelarticons](https://github.com/halfmage/pixelarticons) (MIT licence)
- All state persisted in localStorage
- Responsive: portrait mobile, landscape mobile (v-pet layout with buttons on right), and desktop
- Sound via Web Audio API with persistent mute toggle
