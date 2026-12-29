# Similar Projects Survey & Positioning Comparison (English)

> **Disclaimer**: This independent survey is not affiliated with, endorsed by, or sponsored by Giant Army or Universe Sandbox. Names are used for descriptive comparison only; trademarks belong to their respective owners.

> Subject: [qingfengOfficial/planetary-physics-engine](https://github.com/qingfengOfficial/planetary-physics-engine) (planets-engine v3.65.0)
> Survey date: 2026-12-29
> Data sources: GitHub Search API and GitHub REST API (repository metadata + public READMEs)
> Notes: Stars, licenses, languages and last-updated dates are snapshots from 2026-12-29. Feature comparison is based on public descriptions and READMEs, not a source-level audit of every repository.
> 中文版：[SIMILAR_PROJECTS.md](SIMILAR_PROJECTS.md)

## Conclusion

There are similar projects on GitHub, but **few open-source projects directly target the same niche**:

- Universe Sandbox itself is commercial closed-source software and is not open-sourced on GitHub.
- The high-star projects fall into two main groups: **solar-system / astronomy visualizers** (Celestia, OpenSpace, Solar-Wanderer, jsOrrery) and **N-body gravity libraries/demos** (nbodysim, particular, grav_sim).
- Searching for direct "Universe Sandbox clone/like" repositories returns only a handful of small projects with 0–2 stars, mostly experiments or half-finished demos.
- **The open niche**: an open-source, cross-platform (browser + Node), single-file zero-dependency TypeScript engine covering 18 planetary physics/evolution subsystems. This repository is currently the one that fills that niche.

## Similar project list

### 1. Solar-system / universe simulators (closest interactive form)

| Project | Stars | Language | License | Last updated | Positioning & notes |
|---|---:|---|---|---|---|
| [KikiLetGo/UniverseSim](https://github.com/KikiLetGo/UniverseSim) | 284 | JavaScript | None | 2021-02-20 | Universe simulation program with binary-star, three-body and collision scenario data; unmaintained |
| [qunabu/Gravity](https://github.com/qunabu/Gravity) | 226 | TypeScript | GPL-3.0 | 2026-09-21 | TypeScript + Three.js solar-system gravity/orbit simulator with a 43-step tour, free explore mode and procedural textures |
| [mgvez/jsorrery](https://github.com/mgvez/jsorrery) | 431 | JavaScript | MIT | 2026-11-28 | WebGL solar-system and orbital-mechanics simulator with date-accurate planet positions |
| [hyqzz/Solar-Wanderer](https://github.com/hyqzz/Solar-Wanderer) | 800 | JavaScript | MIT | 2026-11-13 | 1:1 real-time browser solar-system explorer using NASA JPL ephemerides, WebGL2 + Three.js; exploration focused |
| [celestiary/web](https://github.com/celestiary/web) | 54 | JavaScript | None | 2026-12-21 | Browser astronomy simulator: solar system, stars and galaxies using VSOP87 / ELP ephemerides |
| [tmanderson/Accrete.js](https://github.com/tmanderson/Accrete.js) | 40 | JavaScript | None | 2026-01-27 | Planetary-system formation simulation based on Dole's paper; covers planet formation only |
| [sksalahuddin2828/NASA](https://github.com/sksalahuddin2828/NASA) | 243 | Python | None | 2023-07-14 | Collection of Python 3D visualization projects for planets, orbits and the solar system; unmaintained |

### 2. Research-oriented planetary evolution & astro-visualization

| Project | Stars | Language | License | Last updated | Positioning & notes |
|---|---:|---|---|---|---|
| [VirtualPlanetaryLaboratory/vplanet](https://github.com/VirtualPlanetaryLaboratory/vplanet) | 172 | C | MIT | 2026-12-29 | Virtual Planet Simulator: coupled ODEs for long-term planetary-system evolution; research-focused (habitability, atmospheres, climate) |
| [CelestiaProject/Celestia](https://github.com/CelestiaProject/Celestia) | 2443 | C++ | GPL-2.0 | 2026-12-22 | Real-time 3D astronomy visualization focused on presentation and browsing |
| [OpenSpace/OpenSpace](https://github.com/OpenSpace/OpenSpace) | 1365 | C++ | NOASSERTION | 2026-12-26 | Open-source astrovisualization platform for presenting and exploring large astronomy datasets |
| [cosmoscout/cosmoscout-vr](https://github.com/cosmoscout/cosmoscout-vr) | 432 | C++ | NOASSERTION | 2026-12-23 | Virtual-universe / planetary-dataset visualization platform |

### 3. N-body gravity libraries & physics simulations

| Project | Stars | Language | License | Last updated | Positioning & notes |
|---|---:|---|---|---|---|
| [timokoesters/nbodysim](https://github.com/timokoesters/nbodysim) | 513 | Rust | None | 2021-11-04 | Real-time 3D N-body simulation; unmaintained |
| [Canleskis/particular](https://github.com/Canleskis/particular) | 173 | Rust | Apache-2.0 | 2026-03-06 | Rust N-body interaction library with Barnes-Hut and GPU algorithms; no integrators included |
| [alvinng4/grav_sim](https://github.com/alvinng4/grav_sim) | 140 | C | MIT | 2026-10-19 | C/Python N-body gravity library with 10 integrators and Barnes-Hut |
| [nuzzles/nbody-wasm-sim](https://github.com/nuzzles/nbody-wasm-sim) | 253 | Rust | None | 2022-12-01 | Rust + WebGPU N-body WebAssembly simulation demo |
| [aromanro/SolarSystem](https://github.com/aromanro/SolarSystem) | 67 | C++ | GPL-3.0 | 2025-12-29 | C++ + OpenGL solar-system simulator using Verlet integration |

### 4. Space games / flight simulators (not planetary sandboxes)

| Project | Stars | Language | License | Last updated | Positioning & notes |
|---|---:|---|---|---|---|
| [orbitersim/orbiter](https://github.com/orbitersim/orbiter) | 2032 | C++ | MIT | 2026-12-29 | Orbiter space-flight simulator focused on spacecraft flight |
| [pioneerspacesim/pioneer](https://github.com/pioneerspacesim/pioneer) | 1963 | C++ | None | 2026-12-18 | Space exploration adventure game focused on spaceships and interstellar travel |

## Capability comparison (representative projects)

| Capability | This repo: planets-engine | Gravity | jsOrrery | Solar-Wanderer | VPLanet | Accrete.js | particular / grav_sim |
|---|---|---|---|---|---|---|---|
| Focus | Full-subsystem planetary physics engine | Solar-system orbit simulator / education | Solar-system ephemeris / orbit simulation | Real-time solar-system exploration | Research planetary-evolution simulator | Planetary-system formation | N-body gravity libraries |
| Language / runtime | TypeScript / single-file JS, browser + Node | TypeScript / Three.js | JavaScript / WebGL | JavaScript / Three.js | C / CLI | JavaScript / browser + Node | Rust / C, Python |
| N-body gravity & integrators | Yes (Verlet, Hermite 4/6/8, Barnes-Hut, etc.) | Yes (orbital gravity) | Orbital calculation | Ephemeris positions | Coupled ODEs | Not covered | Yes (library) |
| Collisions & fragmentation | Yes (collision outcomes, fragmentation, fragment budget) | Not mentioned | Not mentioned | Not mentioned | Not mentioned | Not mentioned | Generally not covered |
| Tides, rotation, deformation | Yes (tidal heating/locking, deformation tensors) | Not mentioned | Not mentioned | Not mentioned | Some research models | Not mentioned | Not mentioned |
| Atmospheres, climate, magnetic fields, stellar evolution | Yes (multiple subsystems) | Not mentioned | Not mentioned | Not mentioned | Yes (atmosphere/climate/habitability, etc.) | Not mentioned | Not mentioned |
| Browser 3D rendering / UI | Rendering-agnostic (separate renderer; integrates with Three.js) | Yes | Yes | Yes | No | Simple WebGL demo | No (library) |
| Single-file zero-dependency distribution | Yes (single-file JS, 6,936 exports) | No | No | No | No | No | No |

## Differentiation of this repository

1. **End-to-end physical evolution**: 18 coupled subsystems in one engine, including N-body gravity, collisions and fragmentation, tidal locking and deformation, atmospheres and climate, magnetic fields, planetary rings, stellar evolution, geology, life and radiation.
2. **Engine/renderer separation**: outputs numeric state and events only; can serve as the physics backend for WebGL/Three.js frontends, Node services or AI agents.
3. **Single-file, zero dependencies**: 5,163 TypeScript modules built into a 5.99 MB single-file IIFE (6,936 exports) that runs directly in a browser `<script>` or Node.
4. **Open license**: MIT, suitable for commercial use and further development.
5. **Distinctive features**: post-collision merging and mass/volume/planet-type evolution, plastic deformation and fragment generation are rarely fully implemented in high-star public projects.

## Limitations & notes

- This repository currently has 0 stars and is new; search exposure and community awareness are still growing.
- Broad queries (e.g. planet simulator, solar system simulator) return 1,000+ results and are hard to rank in the short term; precise long-tail queries (universe sandbox engine, universe sandbox alternative, 开源 宇宙沙盘, etc.) already rank near the top.
- The comparison is based on public repo descriptions and READMEs; for decision-grade comparison, a source-level feature audit of candidate projects is recommended.