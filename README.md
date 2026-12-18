# 🐸 Lily Pad Hop

**Hop between lily pads on an evening pond. Don't fall in!**

A small 3D arcade game for the browser. Hold to charge your jump, release to leap to the next lily pad, and keep moving: every pad you stand on slowly sinks. Land in the center for a PERFECT bonus and snap up dragonflies mid-air.

▶️ **Play:** https://ikamtambukapa-ship-it.github.io/katak-teratai/

Made for the **Meshy Z-Axis Awards, Gaming track**.

## How to play
| Action | Touch / Mouse | Keyboard |
|---|---|---|
| Charge the jump (frog crouches, power bar fills) | Hold anywhere | Hold Space |
| Jump to the next pad | Release | Release Space |
| Pause | ⏸ button | P / Esc |

- The pad under you **slowly sinks**, so don't wait too long.
- Land in the **center** of a pad: **PERFECT! +2**
- Catch a **dragonfly** in mid-air: **+5**
- Pads drift sideways and the gaps get wider the further you go.

## 3D models: made with Meshy AI
The game is built around **three Meshy models**, each made from a concept image:

| Meshy model | Used in the game as |
|---|---|
| **Leafy Little Frog** | The player: squashes while charging, stretches in the air, tumbles when it falls |
| **Emerald Lily Pad** | Every platform on the pond (one model cloned, scaled and rotated), including the pads that sink and drift |
| **Crystal Lotus Bloom** | Lotus flowers sitting on the pads, decorating the whole pond |

## Tech
- three.js (WebGL), bundled into a single HTML file, so it also works offline
- A tiny custom GLB parser loads the embedded Meshy models
- Sound effects synthesized live with the Web Audio API
- English / Bahasa Indonesia
- Best score saved on your device
