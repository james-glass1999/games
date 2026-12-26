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
| Pause / sound | Buttons at the top | P / M |

## How it's built

Each game is one HTML file in its own folder, with no build step and no dependencies apart from a web font. The art is drawn in code and the music is generated in the browser. Open a game's `index.html` to play it.

To add a game, give it a folder with its own `index.html`, then copy a block in the main `index.html`.
