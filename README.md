# Digimon Tamagotchi

A browser-based Digimon virtual pet inspired by the classic Tamagotchi. Raise your Digimon from egg to Mega, with branching evolution paths based on how you care for it.

## How to Play

1. Open `index.html` in any modern browser
2. Your egg will hatch after a few moments
3. Take care of your Digimon by feeding, training, and keeping it happy
4. Battle wild Digimon to gain strength
5. Meet evolution conditions to digivolve through 6 stages

## Features

- **Full evolution tree**: Baby → In-Training → Rookie → Champion → Ultimate → Mega
- **Stat-driven evolution**: Your care decisions (feeding, training, discipline) determine which Digimon you get
- **Battle system**: Turn-based fights with type advantages (Vaccine > Virus > Data > Vaccine)
- **Pixel art sprites**: Colourful Game Boy-era aesthetic, all generated in-browser
- **Persistence**: Your Digimon is saved to localStorage — it remembers you between visits
- **Time passes**: Your Digimon gets hungry while you're away (but won't die from neglect overnight)

## Controls

| Button | Action |
|--------|--------|
| Feed | Restore hunger (increases weight) |
| Train | Boost strength (costs hunger) |
| Battle | Fight a random opponent for XP |
| Sleep | Toggle lights for rest (restores energy) |
| Clean | Clean up waste |
| Stats | View detailed stats |
| Scold | Discipline when misbehaving |

## Evolution Paths

Good care (low care mistakes, high stats) → stronger evolutions (Greymon, MetalGreymon, WarGreymon).
Poor care (high care mistakes) → weaker evolutions (Numemon line).

## Tech

Single self-contained HTML file. No dependencies, no build tools, no server required.
