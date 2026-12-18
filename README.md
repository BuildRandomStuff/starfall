# Starfall Wardens VR

An original sci-fi orbital-drop shooter for WebXR headsets (Meta Quest 2/3/3S/Pro in Quest Browser), also playable on desktop with mouse and keyboard. Everything lives in one HTML file, built with Three.js.

**Play:** https://buildrandomstuff.github.io/starfall/ — open it in Quest Browser and press **Enter VR**.

## What you do
- Walk the carrier *Long Vigil*. Pick a planet on the holo table, set your loadout in the armory, buy ship modules with samples and armor paint with medals, then launch from the drop pod.
- On the planet, activate two relays and hold the area while they uplink. Search outposts and collect samples, then call the shuttle at the pad and defend it until it lands.
- Samples only count if you extract. If you go down, you drop them where you fell.
- Four worlds: forest, desert, ice and volcanic, each with its own weather and enemies.

## Controls
| | Quest / VR | Desktop |
|---|---|---|
| Move | Left stick (click to sprint) | WASD, Shift to sprint |
| Turn | Right stick (snap or smooth) | Mouse |
| Fire | Right trigger | Left click |
| Reload | A | R |
| Use | Left trigger, or press buttons with your hand | E (click on the ship) |
| Stim | X | F |
| Uplinks | Hold left grip, flick right stick for the code, throw the beacon and let go | Hold Q, enter the code with WASD or arrows, release Q |
| Menu | Y / B | Esc |

Uplink codes: Orbital Lance → → ↓ ↑ · Strafing Run ↑ → ← · Supply Pod ↓ ← ↓ → · Sentry Turret ↓ ↑ → ↓

Comfort options (snap angle, smooth turning, vignette, move speed, weapon hand) are on the carrier's left wall. Progress saves in the browser's local storage.

## Run locally
WebXR needs HTTPS or localhost:
```
npx serve .
```
