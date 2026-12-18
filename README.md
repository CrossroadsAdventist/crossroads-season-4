# Crossroads — Season 4 player (GitHub Pages)

A shareable web player for the Season 4 episodes of Crossroads.
Season 4 starts with Episode 83, "The Seat I Saved" (Florence,
2026-12-18, 14:18, QC PASS). Audio files stay in the Season 2 deploy
folder (`crossroads-season-2` repo) and are loaded by absolute URL, so
no MP3s are duplicated. This is the no-Spotify route for Hanna's mom.

Live at: https://crossroadsadventist.github.io/crossroads-season-4/

To add a future Season 4 episode: drop the master in the Season 2
deploy folder, add its entry to EPISODES in this folder's index.html
(absolute Season 2 Pages URL), regenerate episodes.json
(`python3 gen_episodes_json.py player-deploy-s4`), rebuild the
continuous chunk (append-only, last chunk), re-run build_combined.py,
commit and push each repo. Resume key: `crossroads-s4`.
