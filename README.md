# Cat Chase

A 3D browser game made with three.js. You play as a cat and have 60 seconds to catch as many mice as you can.

## ▶ Play

**https://willa15.github.io/cat-mouse-game/**

You can also download `index.html` and double-click it. You need an internet connection the first time so three.js can load.

## How to play

| Action | Keys |
| --- | --- |
| Move (top-down view) | WASD or arrow keys (press two at once to move diagonally) |
| Move (cat's eyes view) | W / ↑ forward, S / ↓ back, A / D or ← / → turn |
| Jump | Space |
| Pounce (quick lunge, 1.5 s recharge) | Shift |
| Cat ability | E (each cat has its own, see below) |
| Music on / off | M (the pause screen also has music and sound effect toggles) |
| Pause / resume | Escape to pause, Space to resume (the pause screen also has Quit to main menu) |
| Start / play again | Space or the on-screen buttons |

**On a phone or tablet:** drag the joystick (bottom-left) to move, and tap Jump, Pounce or the pause button.

- You catch a mouse by touching it, and each catch is worth 1 point.
- **Golden mice** run faster and are worth 3 points.
- **Mice carrying cheese** are worth 1 point and add 5 seconds to the timer.
- Catch mice back to back (within 2.5 seconds of each other) to build a combo: the 2nd catch in a row scores x2 and every catch after that scores x3.
- The round ends when the timer reaches 0.
- Obstacles are low enough to jump onto. Hop over them to cut across while the mice have to run around.
- Chased mice sometimes hide behind an obstacle. Go around it or jump on top to flush them out.
- Your best score for each cat and level is saved in your browser.
- After each round, the results screen shows your score and a few quick stats. Press **Game breakdown** for the full picture: points from mice vs. combo bonus, golden and cheese mice, longest combo, abilities, pounces and jumps used, and a timeline of when each catch happened, plus one tip for next time.
- In the cat's eyes view, a small map in the corner shows where the mice are.

## Hide & Seek mode

Pick **Hide & Seek** under Mode on the main menu. It is played through the cat's eyes only, on one of two maps (pick one under Choose a map):

- **House:** two floors connected by a staircase. Downstairs has a living room, kitchen, dining room and front hall. Upstairs has two bedrooms, a bathroom and a landing.
- **Office:** two floors of the Whisker Works office. Downstairs has the lobby and reception, open-plan desks, a glass meeting room, a copy room and a break room. Upstairs has a big office, a small office, a server and storage room, a games lounge and a block of cubicles. Check under desks, tables and the ping-pong table.
- 6 mice hide under and behind the furniture, 3 on each floor.
- Get close to a mouse and it runs. If you lose it, it hides again nearby.
- Find all 6 before the 2-minute timer runs out. Your fastest time for each cat is saved.
- Walk up the stairs to search upstairs. You can jump onto beds and tables to reach mice hiding underneath.

## Cats, levels and views

Pick your mode, cat, level and view from the numbered steps on the main menu, then press Start in the bar at the bottom (it also shows your current setup and best score). The controls are under **How to play** on the menu. You can also change everything on the end-of-round screen under **Change mode, cat or level** before playing again:

- **Cats:** Ginger, Shadow, Siamese, Smokey
- **Levels:** Beach, Garden, City Streets, Kitchen, Night Park
- **Views:** Top-down (the whole arena from above) or Cat's eyes (1st person, seeing what the cat sees)

## Cat abilities

Press **E** (or tap **Skill** on a touch screen) to use your cat's ability. It then recharges; the bar under its name in the top-right corner fills back up and a chime plays when it's ready. Abilities work in both modes.

| Cat | Ability | What it does | Recharge |
| --- | --- | --- | --- |
| Ginger | Zoomies | Runs 45% faster for 3 seconds | 12 s |
| Shadow | Sneak | Turns see-through, and mice don't notice you for 4 seconds | 14 s |
| Siamese | Yowl | Freezes every mouse within 7 steps for 2.5 seconds | 12 s |
| Smokey | Big Swipe | Doubles how far away you can catch a mouse for 4 seconds | 12 s |

## Sound

Every level has its own background tune, and there are sounds for jumping, pouncing, combos, abilities, the countdown and the last 10 seconds. All of it is made in the browser with the Web Audio API, so there are no sound files. Press M to turn the music on or off.
