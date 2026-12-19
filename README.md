# Starfall Wardens VR

An original sci-fi orbital-drop shooter for WebXR headsets (Meta Quest 2/3/3S/Pro in Quest Browser), also playable on desktop with mouse and keyboard. Everything lives in one HTML file, built with Three.js.

**Play:** https://buildrandomstuff.github.io/starfall/ — open it in Quest Browser and press **Enter VR**.

## What you do
1. **Pick a world.** Grab the glowing handle on the war table (or point and pull the trigger). A top-down star map opens with **75 planets** split between three factions: the **red** sector (Rustline machines), the **yellow** sector (Chitter swarm) and the **purple** sector (the Hollow, the walking dead). Move the cursor with the stick and select a planet. The *Long Vigil* then makes an **FTL jump** there: VIGIL, the ship's AI, announces it over the PA (chime plus a voice and caption), the stars stretch into a warp tunnel and the new planet swings into view.
2. **Pick a mission.** The planet becomes a 3D globe. Roll it with the stick; the mission pin facing you is selected. There are 12 mission types (see below).
3. **Pick a landing zone** on the mission map. The map shows **enemy intel**: heavy camps with the unit type (Tank, Charger, Abomination...), patrol routes, the target and extraction. Put the marker on the objective for a **hot drop**: you land right at it, and your pod kills anything under it on impact. Also on this screen: and set the **difficulty from 1 to 10** (right stick flick, or Z / X on desktop). Difficulty scales enemy numbers, toughness, heavy units, time limit and rewards.
4. **Board.** Step onto one of the four drop platforms at the back of the bay to drop down into your pod. Choose your primary, armor, equipment and four uplinks there.
5. **Salute to drop.** Squeeze the right grip and hold your fist to your chin (T on desktop). In a squad, the pods launch once everyone has saluted.
6. **The drop** is a 20-second ride: the pod falls away from the carrier, burns through the atmosphere, punches through the clouds and fires its retro thrusters over the landing zone, with your squad's pods falling alongside. On desktop you watch from a chase camera; press Space or Enter to skip ahead to the cloud break.

## Mission types

| Mission | What you do |
|---|---|
| Light the Relays | Start two uplink relays and hold each area while it syncs. |
| Purge the Nests / Foundries / Crypts | Destroy three enemy structures. Explosives work best. |
| Eliminate the faction leader | Hunt down the Hivelord, Siege Crawler or Gravelord. |
| Recover the Black Box | Reach a crashed probe and hold while its flight data uploads. |
| Fire the Sunspear | Prime the fuel pump, enter the launch code on the arrow keypad, then watch the missile clear the silo. |
| Silence the Jammer | A tower blocks every uplink within 55 m. Fight in without call-ins, enter the override code and blow it up. |
| Tap the Deep Vein | Start a core drill and keep it alive. Enemies attack the rig; if it stalls, restart it. |
| Lead the Survivors Out | Open a shelter and walk colonists to the lifter. They only move while a Warden is close, and the enemy hunts them. |
| Restore the Battery Bank | Carry three power cells from a crash site to a battery bank. Carriers are slower and drop the cell if they fall. |
| Cull the Brood / Scrap the War Column / Lay the Horde to Rest | Kill a set number of hostiles while they keep pouring in. |
| Lightning Raid | Four structures packed close together, on a much shorter timer. |
| Claim the High Ground | Raise the Warden standard on a hilltop. It only climbs while you stand by it and no enemy is within 20 m. |

Code consoles: point at the arrows on the screen and pull the trigger (VR), or stand at the console and press the arrow keys (desktop). A wrong input resets the sequence. Every mission state, including codes, survivors, carried cells, the drill and the flag, is synced in co-op.

Maps are 640 m across, with six outposts, five ultra caches and up to six heavy camps. Every mission map is generated from its own seed: terrain, craters, ridges, water, lava, objective sites, outposts, ultra caches and patrols are different each time.

## Factions
Each faction fights differently and has its own lineup:
- **Chitter swarm:** Skitters, Crawlers, Spitters (acid lobs), Leapers (pounce), Shriekers (flyers), Brutes, Chargers (armored front), Nests, and the Hivelord.
- **Rustline machines:** Troopers, Scrappers, Drones, Rocketeers, Berserkers, Bulwarks (shield walls), Stompers, Tanks, Foundries, and the Siege Crawler.
- **The Hollow:** Shamblers, Runners, Bloaters (burst on death), Husks, Wailers, Wraiths (floating), Abominations, Crypts, and the Gravelord.

## Uplinks (31)
Enter a direction code on the wrist pad, then throw the beacon with your gun hand. Throws are aim-assisted and reach 40 m or more.
- **Orbital:** Lance, Barrage, Nova, Rail Shot, Walking Barrage, Cryo Burst, Stasis Field, Smoke Screen
- **Air:** Strafing Run, Starburst Cluster (a firework of 32 bomblets), Napalm Run, Hunter Missiles (lock on and chase targets), Bunker Buster
- **Sentries and fields:** MG, Rocket, Tesla and Mortar sentries, Minefield, Shield Dome, Medic Field, Decoy Beacon
- **Support weapons:** charge-up Rail Cannon, Rocket Launcher, lock-on Seeker Launcher, Hailstorm MG, Flamethrower, Arc Thrower, Grenade Launcher (switch with B or 1/2)
- **Titan Exosuit:** a walking tank with a gatling arm and a rocket pod, plus Reinforce and Supply Pod.

Buy uplinks with requisition on the uplink board (left wall) and carry four.

### Titan Exosuit
Walk up and board it. The hull, pelvis and each arm take damage separately; losing an arm loses that weapon, and pelvis damage slows it. When it's wrecked you get **5 seconds** to get out and run before it self-destructs. If the final hit lands on the **pelvis**, or **both arms are already gone**, it blows immediately with no warning.

## Progress
- **Requisition** (missions) buys weapons, armor and uplinks. **Medals** come from missions, side objectives and challenges.
- **Ultra** is found in purple ultra caches on every map, and earned from challenges and major orders. Ultra caches are personal, not shared.
- **Battle bonds** cost **1000 ultra** each to unlock. Then spend medals on their items: the TC-9 Thunderclap heavy machine gun, SL-3 Sunlance plasma rifle, RX-8 Reaper, Juggernaut, Phoenix and Wraith armor, the Aegis shield pack, Overclock module, Field medic kit and paints. Bond gear is yours alone.
- **Challenges** (right wall) pay ultra and medals, then the bar rises for the next tier.
- The **galactic war** tracks liberation for every planet and faction, plus a major order.

## HUD and mechanics
- Futuristic HUD with a compass across the top, vitals, ammo/stims/grenades/lives, and the mission timer. In VR it floats in your view (it can be turned off in settings).
- **Wrist map** on your off-hand wrist: a minimap plus the objective list. Point your gun hand at an orange objective and pull the trigger to **pin** it to the compass (P on desktop cycles pins).
- **Dive:** double-tap X (Space on desktop) to dive one to two meters. You're briefly invulnerable, but it costs a lot of stamina. Hold X to stim.

## Co-op (up to 4 players)
Aboard the carrier, use the **Squad co-op** panel on the back wall.
- **Host a squad** gives you a 5-digit code. Friends type it in under **Join a squad**.
- The host sets the mission on the star map. Everyone boards a pod and salutes, and the squad drops together. Friends who join during a mission board a pod and salute to drop in next to the host.
- Reinforcements, samples and extraction are shared. Ultra caches, bonds and challenges are personal.
- **Mic** turns on proximity voice chat. VR and desktop players can play together.

Co-op is peer-to-peer (WebRTC via [PeerJS](https://peerjs.com)). The host runs the mission and the public PeerJS signaling server connects players, so everyone needs internet access. For a local test server run `npx peerjs --port 9000` and open the page with `?peer=localhost:9000`.

## Controls
| | Quest / VR | Desktop |
|---|---|---|
| Move | Left stick (click to sprint) | WASD, Shift to sprint |
| Turn | Right stick (snap or smooth) | Mouse |
| Fire | Right trigger | Left click |
| Reload / swap weapon | A / B | R / 1, 2 |
| Grenade | Left trigger (when not pointing at anything) | G or right click |
| Use | Point and pull a trigger, or press with your hand | E or click |
| Dive / stim | Double-tap X / hold X | Space / F |
| Uplinks | Hold left grip, flick right stick for the code, throw with the right hand and release the trigger | Hold Q, enter the code with WASD or arrows, release Q |
| Star map | Left stick, A select, B back, right stick flick for difficulty | WASD, Enter, Backspace, Z / X |
| Salute (in pod) | Right grip, fist to chin | T |
| Exosuit | Right trigger gatling, left trigger rockets, B exit | Left / right click, E exit |
| Menu | Y | Esc |

Comfort and graphics options (snap angle, smooth turning, vignette, move speed, weapon hand, shadows, VR HUD) are on the carrier's left wall. Progress saves in the browser's local storage.

## Run locally
WebXR needs HTTPS or localhost:
```
npx serve .
```
