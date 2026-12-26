# OpenSCAD mesh and tooling gotchas

Observed behaviour while building parametric parts for FDM printing with OpenSCAD 2021.01 (stable) and a 2026 nightly on Windows (Git Bash). Facts only; the prescriptive rules for the 3d-models repo are in its own `docs/standards/openscad.md`.

## Join and cut artifacts in the exported STL

- Union of two solids that touch exactly face to face produced hundreds of non-manifold edges. A 0.001 mm overlap produced zero-area triangles (a sliver thinner than 1e-4 mm). A 0.02 mm overlap was clean.
- A cut plane that passes exactly through existing vertices (a sweep slice at the trim angle, a ridge valley at the trim angle) produces zero-area triangles at the cut. Moving the sample angles or the pattern phase so the plane falls mid-edge removed them.
- Two surfaces meant to coincide but built by different methods (a `circle()` or `cylinder()` with `$fn` facets, an `offset()` arc, a hand-sampled arc) differ by a few microns. A cutter bounded by one and a solid bounded by the other leaves sliver faces along the join, visible as tearing on a curved surface in a slicer. Building both from the same explicit point list gave identical vertices and no slivers.
- Three collinear vertices on a cap (an arc that joins a straight edge tangentially) give a few zero-area triangles that are harmless. They are not the same defect as the slivers above.
- A swept `polyhedron()` needs faces listed clockwise as seen from outside. A mirrored sweep must have every face reversed.

## Offset, rounding and facets

- `offset(r = ...)` follows `$fn`/`$fa`/`$fs` for its arc segments. With a wrapper file that does not set `$fn`, a preview shows 3 to 4 segments per quarter circle where the real file has 50 to 200.
- `$fn` assigned at the top level of a file that is pulled in with `use <...>` is not applied to modules called from the wrapper. Set `$fn` in the wrapper that renders it.
- `offset(r = f) offset(delta = -f)` (an opening) rounds every convex corner of the 2D shape, not only the one wanted. Confine the result to a box over the edge of interest.

## Syntax limits hit

- Geometry cannot be assigned to a variable (`slot = translate(...) square(...)` is a parse error). Use a module.
- `include <file>` is a parse error inside a block that is a child of `difference()` when the included file contains `use <...>` statements. Give the included file a parameter (for example `section = false`) and do the `difference()` inside it, set with `-D section=true`.

## CLI on Windows with Git Bash

- `openscad.exe` does not read MSYS paths such as `/c/Users/...` or `/tmp/...`: `use <...>` fails with "Can't open library". Use `C:/Users/...` in `use` lines and in `-o` paths.
- Python started from Git Bash resolves `/tmp` to a different folder than Git Bash does. Convert with `cygpath -w` before passing a path to Python.
- `--render` forces a full render for PNG export; without it the PNG is a preview. In both, a `color("red")` on a cut shows on the cut faces of the image, but it is not in the STL.
- `--camera=cx,cy,cz,rx,ry,rz,dist` with `--projection=o` gives a usable orthographic section view when a `difference()` removes half the part.
- OpenSCAD writes ASCII STL by default; the `3d-models` render script writes binary, so a locally exported STL does not byte-match the committed one.

## Transform order and clearance checks

- `translate(t) rotate([-90, 0, 0]) child` applies the rotation first, so a translate written outside the rotate moves in the world frame, not the child's. After `rotate([-90, 0, 0])` the child's local +y is world -z; a slot cut placed with `translate` inside the rotate needs its z position negated, outside it does not (a sign slip put all slots at negative z and the cut silently missed).
- `multmatrix` with a negative determinant (a mirrored frame) renders and exports without complaint; only the handedness of asymmetric details flips.
- A tangent quarter-circle fillet between a wall and a floor is one polygon: centre at (wall x + r, floor y + r), arc points at `centre + r*[cos a, sin a]` for a from -90 to -180. It is tangent to both, so it has no step; a spline joined to a lens-following arc looked wavy.
- A clearance check without a mesh viewer: `intersection()` of the part with the keep-out volume (belt path, pulley, lens cylinder grown by the margin) exported to STL. An empty result makes the CLI print "Current top level object is empty" and write no file, which means no overlap; a written file means a hit.
- Concentric circle `hull()` slots add zero-area collinear triangles to the exported mesh; a strict degenerate-triangle check counts them, the slicer does not care.

## Checking an STL without a slicer

A short script over the exported triangles finds the defects above: for every directed edge, it must occur once and its reverse once (otherwise the mesh is not watertight), and the triangle area must be above about 1e-6 mm2 (otherwise a sliver or a collapsed triangle). Vertices need rounding to about 1e-4 mm before the edge match.

## Sites that block fetching model pages

- Printables pages return a Cloudflare challenge to a plain HTTP fetch; a headed Chrome driven over the DevTools protocol returns the page text. Thingiverse and AstroBin thread bodies loaded the same way; an AstroBin thread fetched without a browser returned only the site title.
- An Amazon product page returned a "continue shopping" captcha page to the local fetch service; headed Chrome returned the full listing text.
