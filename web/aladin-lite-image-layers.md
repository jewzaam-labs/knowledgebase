# Aladin Lite image layers

Observed on Aladin Lite 3.9.4 in a web sky viewer:

- Image layers accept JPEG or PNG only, not WebP.
- PNG alpha is blended over lower layers and the background, for both preview overlays and tiles, even when `imgFormat` is `'jpeg'`.
