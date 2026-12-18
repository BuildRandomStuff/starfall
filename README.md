# Starfall Wardens VR

An original sci-fi orbital-drop shooter for WebXR headsets (Meta Quest 2/3/3S/Pro in Quest Browser), also playable on desktop with mouse and keyboard. Everything lives in one HTML file, built with Three.js.

**Play:** https://buildrandomstuff.github.io/starfall/ — open it in Quest Browser and press **Enter VR**.

## What you do
- Walk the carrier *Long Vigil*. Pick a planet on the holo table, set your loadout in the armory, buy ship modules with samples and armor paint with medals, then launch from the drop pod.
- On the planet, activate two relays and hold the area while they uplink. Search outposts and collect samples, then call the shuttle at the pad and defend it until it lands.
- Samples only count if you extract. If you go down, you drop them where you fell.
- Four worlds: forest, desert, ice and volcanic, each with its own weather and enemies.

## Co-op (up to 4 players)
Aboard the carrier, go to the **Squad co-op** panel on the back wall, left of the drop pod.
- **Host a squad** gives you a 5-digit code. Share it with your friends.
- **Join a squad**: type the code on the panel's keypad (or the number keys on desktop).
- The host picks the planet and launches the drop pod, and the whole squad drops together. Friends who join while a mission is underway drop in next to the host.
- Reinforcements, samples, requisition and medal finds are shared. The shuttle leaves when every living squad member is on the pad. Each player keeps their own progress and upgrades.
- **Mic** turns on voice chat (also in the in-game menu). Teammates get quieter the farther away they are.
- VR and desktop players can play together.

Co-op is peer-to-peer (WebRTC via [PeerJS](https://peerjs.com)). The host's game runs the mission, so the host needs a decent connection. It uses PeerJS's free public signaling server, so all players need internet access. For a local test server, run `npx peerjs --port 9000` and open the page with `?peer=localhost:9000`.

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

Comfort and graphics options (snap angle, smooth turning, vignette, move speed, weapon hand, sun shadows) are on the carrier's left wall. Sun shadows default to **Auto**: on for desktop, off in VR to keep the frame rate up on standalone headsets. Progress saves in the browser's local storage.

## Look
Armor, weapons, enemies, drop capsules, the sentry, the strike craft and the shuttle are built in code from beveled and faceted parts. Parts that share a material are merged into one mesh to keep draw calls low on Quest. Lighting uses filmic tone mapping and reflections from an environment map generated for each planet's sky. Effects include noise-shaded fireballs, smoke, sparks, debris, shockwave rings, scorch marks, travelling tracers and muzzle flashes.

## Run locally
WebXR needs HTTPS or localhost:
```
npx serve .
```
