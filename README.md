# SSMP (Side-Scrolling Maze Puzzle)

An open-source exploration-platformer engine — a metroidvania engine of
gameplay mechanics, map-editor features, and functionality. **SSMP is an
independent project. It is not affiliated with, endorsed by, or connected
to Nintendo, and it contains no Nintendo assets, art, music, maps,
characters, names, or branding.** All game content shipped with the engine is original
placeholder material made for this project; the engine implements genre
mechanics and conventions (ability-gated exploration, interconnected maps,
sequence-aware progression) that belong to the genre, not to any one game.

## Scope — confirmed by Robert, Dec 18, 2026

**Gameplay mechanics, map-editor features, and functionality only.** No
game content, no assets, no IP — SSMP is the machine that makes this kind
of game, not a game. Everything below is systems and tooling.

## Capability scope — three layers, built in order

### Layer 1 — 2D core (built first)
**Capability target: the full 2D class** — the whole 2D line's capability
set (the early tile-era entries through the handheld-era refinements and
the modern entries alike), not any single entry's feature list. If a
capability exists anywhere in the 2D class, Layer 1's systems account for
it.
Tile-based rooms and an interconnected world map; a player controller with
run/jump/wall interaction; ability-gated progression (new verbs open new
routes through old space); a persistent map system with per-room discovery
state; save stations / save data; enemy and boss patterns as data; a room
editor path. This is the foundation everything else stands on, and it is
the first build target.

**The map editor is a first-class component of Layer 1**, not an
afterthought: room and tile editing; ability-gate wiring (place a gate,
declare which ability opens it, see the world's reachability change);
interconnected-map layout (rooms, connections, and the world graph as one
editable view); enemy and item placement as data; and an in-editor
playtest loop (jump from editing a room to playing it and back without a
restart).

### Layer 2 — 2.5D presentation
The same simulation and world model rendered with 3D geometry on a 2D
playfield: parallax depth, dynamic lighting, cinematic camera moves on
rails, and cutscene hooks — without changing Layer 1's data or logic.

### Layer 3 — first-person 3D module
**Capability target: the first-person adventure class** — the full
first-person capability set: first-person platforming and shooting inside
an interconnected, ability-gated world; lock-on targeting; scan-style
information verbs (read the world to learn weaknesses, lore, and routes);
traversal-form morphing; and the same map and progression systems as the
2D layers, experienced from inside the world instead of beside it.
A first-person exploration module on the same world/progression model:
3D movement and aiming, lock-on style targeting, visor/scan-style
information verbs, and morphing between traversal forms — all expressed
through the same ability-gating and map systems as Layers 1–2.

One engine, both modes: the 2D class and the first-person class are two
presentations of a single world/progression model underneath, not two
engines glued together.

## Reference set

Pinned git submodules of legitimately open technology only — libraries and
open engines studied as architecture and used as dependencies. No fan
remakes, no decompilations, no asset collections.

- `refs/core/` — SDL (platform), Box2D (2D physics), Lua + sol2
  (scripting), flecs (ECS), Dear ImGui (editor tooling)
- `refs/2d/` — tmxlite (TMX tile maps), Godot (open engine, architecture
  reference across all three layers)
- `refs/25d/` — bgfx (rendering), raylib (rapid prototyping)
- `refs/3d/` — dhewm3 (open first-person engine, architecture), Jolt
  Physics (3D physics), cgltf (glTF models), OpenAL Soft (3D audio)

## Status

Staged Dec 18, 2026 under the no-build-cycles rule: this repo currently
holds the scope, the builder prompt, and the pinned reference set. No
build has been run. Build order when work starts: Layer 1 first.

*Naming history: first staged as "yokoi" in homage to Gunpei Yokoi,
renamed SSMP on Robert's word, Dec 18, 2026.*
