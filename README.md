# applefork

Press the fork-legged apple with your hand in AR and watch it pop up.
Live: https://jdworkroom.github.io/applefork/ (add `?debug` for a status line)

## How to play
- Tap the apple+ button, then tap the floor to place apples. Tap it again to stop.
- Tap between two pieces of the same height to bridge them with an apple on top; tap the middle of four single apples for a 4+1 pyramid. Up to three levels.
- Press an apple with your palm (or hold a finger on it) and let go: it springs up.
- Trash: tap apples to remove them, top first. Reset: clears everything and re-finds the floor.

## Files
| file | what it does |
|---|---|
| `index.html`, `style.css` | page and buttons |
| `js/main.js` | start-up, buttons, taps, frame loop |
| `js/config.js` | every tunable number |
| `js/state.js` | shared state and page elements |
| `js/pieces.js` | apples, stacks (bridges, pyramids), adding/removing, pose for a press depth |
| `js/physics.js` | press, take-off, flight, landing |
| `js/apple.js` | scanned apple loader and tint; painted stand-in apple |
| `js/fork.js` | fork mesh, colours, flex |
| `js/hands.js` | hand tracking, palm press, hand cut-out drawn over the apples |
| `js/scene.js` | lights, floor, ring, canvas size, screen/world helpers |
| `js/audio.js` | pop and thud sounds |
| `assets/fork.json` | fork mesh used by the page |
| `model/` | Blender fork (`fork.blend`, `fork.glb`) and the script that builds it |

## Credits
- [three.js](https://github.com/mrdoob/three.js) — MIT
- [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) (Hand Landmarker) — Apache-2.0
- [Food Apple 01](https://polyhaven.com/a/food_apple_01) by Poly Haven — CC0 (scanned apple, loaded at runtime)
- [8th Wall Engine Binary](https://github.com/8thwall/engine) — limited-use binary license (see its license and attribution guidelines)
