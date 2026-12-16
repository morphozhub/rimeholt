# Photo to Three.js module

Writes one Three.js module for each prompt photo through the competition witness. One draft is rewritten round by round;
a rewrite stays only when its renders match the photo at least as well. The check asks two front views, and four views
(left, right, slightly below, slightly above) after the whole rewrites of rounds 3 to 9. The plan is in
`miner404/versions.py`, the per-prompt limits are in `miner404/budget.py`.

The writer sees its current renders on the photo's own background colour, so that tones compare directly; the checks use
renders on white.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
