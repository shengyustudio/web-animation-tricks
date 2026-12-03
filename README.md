# Web animation tricks

Four small, self-contained examples of animation techniques we use in our browser games. Each one is a single `index.html` with no build step: open it, read it, copy the part you need.

| Example | What it shows | Live demo | Write-up |
|---|---|---|---|
| [ik-stick-figure](ik-stick-figure/) | Two-bone IK with the law of cosines, and a run cycle driven by one phase variable (Canvas 2D) | [run it](https://shengyustudio.github.io/web-animation-tricks/ik-stick-figure/) | [Two-bone IK stick figure animation](https://shengyugames.com/devlog/two-bone-ik-stick-figure-animation) |
| [ink-brush-strokes](ink-brush-strokes/) | Brush strokes with a width profile, lines that "boil", ink blots and paper grain (Canvas 2D) | [run it](https://shengyustudio.github.io/web-animation-tricks/ink-brush-strokes/) | [A hand-drawn look in a canvas game](https://shengyugames.com/devlog/hand-drawn-ink-canvas-game) |
| [walk-cycle-footprints](walk-cycle-footprints/) | A walk whose phase comes from distance travelled so the feet never skate, with footprints that fade (three.js) | [run it](https://shengyustudio.github.io/web-animation-tricks/walk-cycle-footprints/) | [A three.js walk cycle that does not skate](https://shengyugames.com/devlog/three-js-walk-cycle-footprints) |
| [ocean-buoyancy](ocean-buoyancy/) | Waves from a sum of sines, normals by finite differences, and a boat that floats, pitches and rolls on the same function (three.js) | [run it](https://shengyustudio.github.io/web-animation-tricks/ocean-buoyancy/) | [three.js ocean waves and ship buoyancy](https://shengyugames.com/devlog/stormy-ocean-three-js) |

The three.js examples load three r160 from unpkg through an import map. To run them from disk, serve the folder (`python3 -m http.server`) because browsers block ES modules on `file://`.

These are cut-down versions written for reading. The full scenes are on [shengyugames.com/fun](https://shengyugames.com/fun): a stickman fight against ink beasts, a walk along an island shore, a ship in a storm and a forest stroll.

## Licence

MIT. The examples only; the full game scenes on shengyugames.com are not covered by it.

---

Made by [ShengyuStudio](https://shengyugames.com).
