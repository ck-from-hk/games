# games

Browser games by ck-from-hk. Play: https://ck-from-hk.github.io/games/

## Games

- **Sai Kung Racing** (`sai-kung-racing/`) — Forza-style web racing game set
  in Sai Kung, Hong Kong. Version 0.2.0. Homage to classic Chinese cars (no
  badges), all right-hand drive, left-hand traffic, TC / EN / SC interface.
  Four cars (Hongqi-style limo, Beijing-style jeep, Santana-style sedan,
  Xiali-style compact), 15 events (EV0–EV14), one big Sai Kung map:
  Hiram's Highway, Clear Water Bay Road to Silverstrand, Sai Sha Road to
  Wu Kai Sha, Tai Mong Tsai Road, Man Yee Road, Tseung Kwan O town grid.
  Play: https://ck-from-hk.github.io/games/sai-kung-racing/
- **通鑑三國．仲達傳** (`zhongdachuan/`) — 以司馬懿一生為主軸的傳記式
  回合制戰棋遊戲，現行版本 v0.66.3，100 關（主線 58＋「晉王司馬昭」線
  21＋「魏臣司馬孚」線 21，主線全通解鎖司馬孚線），74 名人物、18 種
  兵種、24 種策略，白話／文言可切換。完整遊戲內嵌於一個約 19 MB 的
  HTML 檔，線上版同為完整單檔，下載該檔即可離線遊玩；建議橫向遊玩，
  Firefox Focus 因記憶體限制可能開不到，請改用 Safari 或 Firefox。
  線上遊玩：https://ck-from-hk.github.io/games/zhongdachuan/
  詳細介紹見 `zhongdachuan/README.md`。

Root `index.html` is the games listing page; each game lives in its own
folder so more games can be added later.

## Sai Kung Racing layout

- `sai-kung-racing/index.html` — small loader. The game itself is one
  self-contained HTML file (Three.js, embedded music and base textures),
  stored split in `sai-kung-racing/parts/part-00.txt` … `part-08.txt`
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

## Zhongdachuan layout and large-file updates

- `zhongdachuan/index.html` — the complete game as one self-contained
  HTML file (about 19 MB, v0.66.3). No loader and no external resources;
  the same file plays online and offline.
- `zhongdachuan/README.md` — full introduction, story lines, systems and
  version history.
- Large single-file updates are assembled by GitHub Actions
  (`.github/workflows/assemble-large-file.yml`): the complete file is
  gzip-compressed, base64-encoded and pushed in chunks to a temporary
  `.assemble/zhongdachuan/` path, with `manifest.json` pushed last to
  trigger the workflow. The runner joins the chunks, decodes, verifies
  size and SHA-256, writes the complete `zhongdachuan/index.html`,
  deletes the chunks and commits — so the published game stays one
  complete file with no loader. If verification fails, nothing is
  committed and the live file is unchanged.

## Hosting

GitHub Pages from `main` root.
