# Games

Original retro-style browser games. Play on your phone or laptop, with nothing to install.

## Último Reparto

A retro arcade game set in Barcelona at night. You're a courier with one last parcel, running from Eixample to Port Vell while the city's delivery drones go rogue. Dodge, zap and throw exploding oranges on your way to the final boss, Hub 9.

![Último Reparto](ultimo-reparto/cover.png)

| | Phone | Laptop |
|---|---|---|
| Run | Drag anywhere | Arrow keys or WASD |
| Zapper | Fires by itself | Z or Space |
| Throw an orange | Orange button | X |
| Light a traca | Pink button | C |
| Pause / sound | Buttons at the top | P / M |

**Pick up:** lost parcels for points, crates for more oranges, a cortado for a triple zapper, shields that each soak up one hit (you can carry two), and tracas, strings of firecrackers that wipe out everything on screen (you can carry three).

**Zapper upgrades:** it gets stronger as you go.

| Neighbourhood | Zapper | What it does |
|---|---|---|
| Eixample | Zapper | One beam |
| La Rambla | Twin zapper | Two beams side by side |
| Barri Gòtic | Arc zapper | Lightning jumps to a second enemy |
| Port Vell | Storm zapper | Three beams in a fan, plus lightning |
| The last plaza | Thunder zapper | Faster, and lightning jumps twice |

**Watch out for:** the drones, and the odd ladrón who sprints at you. One zap and he drops his loot.

## How it's built

Each game is one HTML file in its own folder, with no build step and no dependencies apart from a web font. The art is drawn in code and the music is generated in the browser. Open a game's `index.html` to play it.

To add a game, give it a folder with its own `index.html`, then copy a block in the main `index.html`.
