# Speed Racing: Motorcycle Racing Game

An arcade motorcycle racing game built with HTML5 Canvas, CSS and plain JavaScript. Race four AI opponents across three tracks, collect coins and use nitro to take first place.

All graphics are drawn with code, and all music and sound effects are generated with the Web Audio API. There are no image files, audio files, libraries or paid APIs.

## Features

- Pseudo-3D road with curves, hills and a third-person rear camera
- Three tracks: Coastal Highway, Mountain Road and Night City Highway
- Four AI opponents that change lanes and race at different speeds
- Coins, cones, road blocks and collisions
- Nitro boost with motion blur
- Speedometer, race position, lap counter, minimap and progress bar
- Start screen, countdown, pause, win and lose screens, and restart
- Background music for each track and a coin pickup chime
- Keyboard and touch controls, with a responsive layout

## Getting started

No installation or build step is needed.

1. Download or clone the project.
2. Open `index.html` in a modern browser.

To run it through a local server instead (requires Python 3):

```bash
cd bike-racing
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer left | `A` or `←` | LEFT button |
| Steer right | `D` or `→` | RIGHT button |
| Accelerate | `W` or `↑` | Automatic |
| Brake | `S` or `↓` | BRAKE button |
| Nitro | `Space` | NITRO button |
| Pause / resume | `Esc` | Pause / RESUME buttons |
| Sound on / off | `M` | Speaker button |

## How to play

- Each race is 3 laps.
- Finish 1st to win and unlock the next track.
- Coins add to your total and refill some nitro. Nitro also recharges slowly on its own.
- Avoid cones, road blocks and other riders, because hitting them slows you down.

| Track | Difficulty | Unlock |
| --- | --- | --- |
| Coastal Highway | Easy | Available from the start |
| Mountain Road | Medium | Win Coastal Highway |
| Night City Highway | Hard | Win Mountain Road |

Unlocked tracks, total coins and the sound setting are saved in the browser's local storage.

## Project structure

```
bike-racing/
├── index.html   # Page layout, HUD and menus
├── style.css    # Styling and responsive layout
├── game.js      # Game logic, AI, rendering and audio
└── README.md
```

## Author

**Ali Hamza**

- Portfolio: <https://ali-hamza-portfolio-beige.vercel.app/>
- GitHub: <https://github.com/Alihamza-786>
- LinkedIn: <https://www.linkedin.com/in/alihamza786/>
