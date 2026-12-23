# Ad blockers hide `ad-` prefixed class names

EasyList contains cosmetic rules `##.ad-head`, `##.ad-body` and `##.ad-bar` (checked in `easylist.txt`, 2026-12-23). An element with such a class is hidden in browsers with an ad blocker.

- Symptom: a modal dialog renders as an empty box (computed `display:none` on its header, panes at height 0) for users with an ad blocker, while headless test browsers without extensions render it correctly.
- Class names and ids starting with `ad-` or `ads-` are at risk. Pick another prefix for UI elements.
