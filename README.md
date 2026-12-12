# Planet Strategy — Playable 3D Demo

Welcome to the public showcase of **Planet Strategy** — a real-time planetary strategy, logistics, and trade-route defense game set on a continuous 3D geodesic globe.

👉 **[Play Live in Your Browser (GitHub Pages)](https://dvanderroest.github.io/planet-strategy-demo/)** *(English default with instant **EN | NL** language toggle in the top bar)*

![Planet Strategy — 3D Planet, Trade Routes & Ocean Sea Lanes](screenshots/overview-globe.png)

---

## Key Features in This Live Demo

- **Continuous 3D Geodesic Planet (2,562 tiles):** Geodesic dual sphere (`2,550` hexagons and `12` pentagons) with smooth elevation transitions across oceans, river valleys, plains, dense conifer forests, hills, mountain ranges, snow peaks, and winding rivers.
- **Procedural Terrain Materials, Sun & Dynamic Shadows:** Each biome has distinct surface shading and material texture reacting in real time to sun angle, a visible sun disc, and mountain cast shadows.
- **3D Moon, Phases & Real-Time Ocean Tides:** A textured 3D moon orbits the planet, casts reflected moonlight across night-side hemispheres, and drives coastal/ocean ebb, flood, spring, and neap tides.
- **8 Natural Resources & Autonomous Companies:** Oil, Iron, Copper, Coal, Food, Wood, Stone, and Rare Metals; independent companies automatically open mines along connected roads, stockpile crates, and dispatch haul trucks.
- **Physical Construction Crews & Supply Transport:** Roads (`$35–$65 + Stone`), river bridges (`+Wood`), mountain passes (`+Stone`), ports, and outposts are built step-by-step by deployed crews carrying real materials from your capital stockpile.
- **Ocean-Only Shipping Lanes:** Cargo ships navigating between coastal ports strictly follow contiguous ocean sea lanes around continents and never cross land.
- **Strategic Route Defense:** Protect trade corridors and construction crews from raiders using static fortified outposts and roving road patrol escorts.
- **Instant EN / NL Switching:** Switch seamlessly between English (`$`) and Dutch (`€`) anytime using the **`EN | NL`** toggle in the header without resetting your world.

---

## Screenshots

### 3D Moon, Tidal Simulation & Tile Inspector
Inspect elevation, surface material, real-time sunlight/moonlight state, and tidal height on any coastal or ocean tile alongside the orbiting 3D moon.

![Planet Strategy — 3D Moon, Ocean Tides & Tile Inspector](screenshots/moon-tides-inspector.png)

### Resource Overlay, Crew Construction & Stockpile Management
Switch to the **Resources** overlay, dispatch construction crews across valleys and mountain passes, and track material stockpiles and construction progress in real time.

![Planet Strategy — Resources Overlay & Crew Construction](screenshots/resources-and-logistics.png)

---

## Controls

- **Rotate Planet:** Hold left or right mouse button on the globe and drag.
- **Zoom:** Scroll mouse wheel (or use **`+`** / **`-`** / **`Center`** in the top-left overlay controls).
- **Build & Inspect:** Pick a tool from the bottom toolbar (**Inspect**, **Plan Road**, **Plan Port**, **Outpost**, **Patrol**) and click a tile on the planet.
- **Sun & Moon Sliders:** Scrub time of day / lunar orbital position or keep **Auto** enabled for a continuous cycle.
- **Trade Deals & Simulation Speed:** Sign neighbor treaties in the **Trade** tab and control speed (**`0x`** pause through **`4x`**) in Singleplayer mode, or preview **MP Server** mode (pause locked).
- **Language Toggle:** Switch **`EN`** / **`NL`** anytime in the top-right bar (or append `?lang=nl` / `?lang=en`).

---

> **About the Source Code:** The Unity 6 client, portable C# simulation core, test suite, and dedicated multiplayer server are developed in a private repository. This public showcase repository contains only the playable web demo and showcase media.
