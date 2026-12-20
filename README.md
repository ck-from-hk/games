# games

Browser games by ck-from-hk. Play: https://ck-from-hk.github.io/games/

## Games

- **Sai Kung Racing** (`sai-kung-racing/`) — Forza-style web racing game set
  in Sai Kung, Hong Kong. Version 0.1.1. Homage to classic Chinese cars (no
  badges), all right-hand drive, left-hand traffic, TC / EN / SC interface.
  Two cars, seven events, one Sai Kung map: waterfront, Hiram's Highway,
  Tai Mong Tsai Road, Man Yee Road to the High Island Reservoir East Dam,
  Sai Sha Road.
  Play: https://ck-from-hk.github.io/games/sai-kung-racing/

Root `index.html` is the games listing page; each game lives in its own
folder so more games can be added later.

## Sai Kung Racing layout

- `sai-kung-racing/index.html` — small loader. The game itself is one
  self-contained HTML file (Three.js, embedded music and base textures),
  stored split in `sai-kung-racing/parts/part-00.txt` … `part-07.txt`
  because of upload size limits; the loader fetches the parts, joins them
  byte-for-byte and runs the game. Phones need nothing else.
- `sai-kung-racing/assets/desktop/*.jpg` — fine 2048 textures for desktop
  mode only. They are fetched lazily when desktop mode is switched on
  (default on for non-touch wide screens, off on phones) and are never
  downloaded by phones. If the folder is missing the game falls back to the
  embedded textures. Current files are generated from the embedded texture
  pack with a procedural micro-detail overlay; replace them with true
  hi-res art at the same names/layout (road.jpg keeps the edge-line +
  centre-dash layout).

## Map boundary

Natural, following the original terrain: many gentle hills (gradient about
0.32-0.46) can be driven to the summit; high ridges north and west and the
sea south/east form the boundary. Shallow water is wadeable but slow;
deep water past the orange buoys pushes the car back.

## Hosting

GitHub Pages from `main` root.
