# OpenSCAD 2021.01 command line: renders, exports and slow paths

Observed while modelling a 3D-printed ring with OpenSCAD 2021.01 on Windows 11 (`C:\Program Files\OpenSCAD\openscad.exe`).

## Options

- `-D name=value` overrides a top-level variable; strings need inner quotes, for example `-D 'view="part"'`.
- `--backend` is not recognised in 2021.01 (the command prints its usage text); the manifold backend needs a newer build.
- PNG render works headless: `-o x.png --imgsize=1300,900 --camera=tx,ty,tz,rx,ry,rz,dist --projection=p` (use `o` for orthographic). The default colour scheme has a pale yellow background and no axes or grid.
- A 2D top-level object exports to SVG with `-o x.svg`. Read the first `d="..."` path: coordinates are plain M/L pairs in model units with y negated.
- `rotate_extrude(angle = a)` is available and avoids an `intersection()` with a wedge.
- `text(..., font = "Liberation Sans:style=Bold")` resolves from the bundled fonts.

## Slow paths

STL export uses CGAL, so unions and differences of high-resolution revolve bodies with `text()` are slow. Five 50 degree arcs with engraved text at `$fn = 360` took over five minutes and hit a 300 second limit; with `$fn = 120` for the arcs and `$fn = 8` for the text the same file exported in 30 to 50 seconds. PNG previews do not use CGAL and stay fast.
