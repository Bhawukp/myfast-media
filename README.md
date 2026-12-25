# myfast-media

Packaged media for [MyFAST](https://github.com/Bhawukp/myfast): Blender open movies re-encoded into one house
format (CMAF, 1280×720 H.264 + AAC 96k, 4-second segments) with per-title HLS (`master.m3u8`) and DASH
(`manifest.mpd`). Served by GitHub Pages, which sends `Access-Control-Allow-Origin: *`.

All films © Blender Foundation, licensed Creative Commons (CC BY 2.5 / 3.0 / 4.0 as credited in the MyFAST library).

## Channel graphics and house ads

`ident-*`, `break-out-*` and `break-in-*` are MyFAST's own channel idents and break bumpers, and `ad-*` are house
ads (promos for MyFAST channels and messages about the app), rendered by `scripts/make-ads.mjs` in the MyFAST
repo. Promos contain short excerpts of the CC BY films above, with the film's credit on screen.
