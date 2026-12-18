# Pillow: Runtime Behaviors

Quirks of the Pillow imaging library that are not obvious from its API.

## The Decompression-Bomb Guard Is Process-Global and Has Two Thresholds

`Image.open` checks the pixel count from the header against the module attribute `PIL.Image.MAX_IMAGE_PIXELS` (default 89,478,485, about 89 MP):

- above the limit: a `DecompressionBombWarning` (a warning, the open succeeds);
- above **twice** the limit (about 179 MP by default): `DecompressionBombError` (the open fails).

The limit is one module attribute for the whole process, not a per-call argument. Two consequences:

- **Order dependence.** Code that raises the limit in one helper (for example a wrapper that sets `Image.MAX_IMAGE_PIXELS = cap` before opening) changes the behavior of every later bare `Image.open` in the process. A bare `Image.open` elsewhere then refuses a large image in a fresh process and accepts the same image after the helper has run once. Seen as "the first upload of a 200 MP mosaic fails with `DecompressionBombError`, a retry after any other upload works".
- **Header-only reads are also guarded.** Reading just `im.size` and `im.format` without decoding pixels still goes through the check.

`DecompressionBombError` derives directly from `Exception` (not from `OSError` like `UnidentifiedImageError`); a broad `except Exception` around the open reports it as a misleading "not a readable image".

Route every open through one function that sets the limit first, and apply the application's own cap explicitly on `im.size` after the open.

**Provenance**: reproduced in a test (Pillow 12.x) while reviewing an image upload service for astrophotography mosaics, where 200+ MP images are normal.
