# SSMP (Side-Scrolling Maze Puzzle)

An open-source exploration-platformer engine — a metroidvania engine of
gameplay mechanics, map-editor features, and functionality. **SSMP is an
independent project. It is not affiliated with, endorsed by, or connected
to Nintendo, and it contains no Nintendo assets, art, music, maps,
characters, names, or branding.** All game content shipped with the engine is original
placeholder material made for this project; the engine implements genre
mechanics and conventions (ability-gated exploration, interconnected maps,
sequence-aware progression) that belong to the genre, not to any one game.

## Scope — confirmed by Robert, Dec 19, 2026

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

### Full census — all included works (Dec 19, 2026 convention; pins read back live Dec 29, 2026)

| Path | Source | Pin |
|---|---|---|
| refs/25d/bgfx | https://github.com/bkaradzic/bgfx.git | 480b30456b652d39d5bff0e2cdba07755f3bb910 |
| refs/25d/raylib | https://github.com/raysan5/raylib.git | 1b66cd131a7893607bda76bda3aa4c805d14abcc |
| refs/2d/godot | https://github.com/godotengine/godot.git | 1c20993ef3873430525f437aba20de7a7996c312 |
| refs/2d/tmxlite | https://github.com/fallahn/tmxlite.git | f3264906264bb4795c548e1ae2bcc614bb2a3b86 |
| refs/3d/cgltf | https://github.com/jkuhlmann/cgltf.git | 85cd62382dfea638278962690cf515023f33ed00 |
| refs/3d/dhewm3 | https://github.com/dhewm/dhewm3.git | 505c5c85303b5db3e4a6290550c7dc239c169b6c |
| refs/3d/joltphysics | https://github.com/jrouwe/JoltPhysics.git | e1e237ba59550369145b8f05b0e81a909d8d9e2c |
| refs/3d/openal-soft | https://github.com/kcat/openal-soft.git | e2223265aa984332d2a6f7df288fdfc4072f1e9c |
| refs/core/box2d | https://github.com/erincatto/box2d.git | 1b7aa84014e40caeb90cd80523d08f1473a2ebbc |
| refs/core/flecs | https://github.com/SanderMertens/flecs.git | 3f1850fc6fa8e1b94bb79d5822c7307a1f83704e |
| refs/core/imgui | https://github.com/ocornut/imgui.git | 4ae4a14e113feba6235430a2399253a18da67a60 |
| refs/core/lua | https://github.com/lua/lua.git | febad3d2559631411aaa9916597617ed5a76a185 |
| refs/core/sdl | https://github.com/libsdl-org/SDL.git | de097642587163923b8b1b382543c8550005ff32 |
| refs/core/sol2 | https://github.com/ThePhD/sol2.git | c1f95a773c6f8f4fde8ca3efe872e7286afe4444 |

**Not yet staged:** the engine's own code (Layers 1–3) — no in-house code exists yet; staging held references only, per the no-build-cycles rule. **Platform components:** none — SSMP targets the platforms its `platform` provider (SDL) covers; no platform-specific component is staged.

## Status

Staged Dec 18, 2026 under the no-build-cycles rule: this repo currently
holds the scope, the builder prompt, and the pinned reference set. No
build has been run. Build order when work starts: Layer 1 first.

*Naming history: first staged as "yokoi" in homage to Gunpei Yokoi,
renamed SSMP on Robert's word, Dec 18, 2026.*
