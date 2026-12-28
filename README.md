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

## Planet Crumble

A brick-breaker with a planet in the way. Send the ball through a narrow gap and past the barrier, then watch it multiply as it crumbles the planet block by block. Each new planet has a narrower gap and a wider barrier, and from level 3 the barrier moves.

<img src="planet-crumble/cover.png" alt="Planet Crumble" width="300">

| | Phone | Laptop |
|---|---|---|
| Move the paddle | Drag | Mouse, arrow keys or A / D |
| Launch the ball | Lift your finger | Click or Space |
| Pause | Button at the top | P |

**Catch the tokens:** x3 triples your balls, W widens the paddle, S slows the balls and F adds a safety floor.

## ¡Gaviotas!

You run a beach bar in Barcelona, and the birds want your tapas. Hold them off with a soda siphon. If one grabs a plate, hit it before it gets away, then catch the plate as it falls. Every fourth wave brings Don Gaviota, the boss.

<img src="gaviotas/cover.png" alt="¡Gaviotas!" width="300">

| | Phone | Laptop |
|---|---|---|
| Move | Drag anywhere | Arrow keys or A / D |
| Spray | Fires by itself | Hold Space |
| Pause / sound | Buttons at the top | P / M |

**Catch the power-ups:** lemon sprays three ways, a cortado sprays faster, ice slows the birds, a parasol blocks one hit and a fresh tapa brings a plate back.

## ¡Vecinos!

Two neighbours on facing Barcelona rooftops knock a ball across the lane with their brooms. Every miss costs a flowerpot, and losing all six ends the match. Beat five neighbours in turn, or play a friend on the same phone or laptop.

<img src="vecinos/cover.png" alt="¡Vecinos!" width="300">

| | Phone | Laptop |
|---|---|---|
| Move | Drag anywhere | Mouse, arrow keys or A / D |
| Two players | One thumb on each half of the screen | A / D for the top roof, arrows for the bottom |
| Pause / sound | Buttons at the top | P / M |

**Curve and smash:** move as you hit to bend the ball. After five hits your broom glows, and a fast swipe sends a smash.

**Hit the washing:** a shirt makes your broom longer, a towel slows your neighbour, socks add a second ball and a sheet grows a pot back.

## How it's built

Each game is one HTML file in its own folder, with no build step and no dependencies apart from a web font. The art is drawn in code and the sound is generated in the browser. Open a game's `index.html` to play it.

To add a game, give it a folder with its own `index.html`, then copy a block in the main `index.html`.
