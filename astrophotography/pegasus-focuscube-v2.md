# Pegasus Astro FocusCube v2: published geometry and what is missing

FocusCube v2 is discontinued (replaced by FocusCube3, which has different dimensions). Facts below come from the vendor's [product page](https://pegasusastro.com/products/focuscube-2-universal/), the [manual](https://pegasusastro.com/wp-content/uploads/2022/05/FocusCube-v2-manual.pdf) and the [universal installation guide](https://pegasusastro.com/wp-content/uploads/2022/05/Universal-installation-guide.pdf).

## Published

- Enclosure: 56 x 63 x 39 mm. Weight 280 g on the product page, 300 g in the manual.
- Motor shaft: 5 mm. Couplers supplied for 4 to 8 mm focuser shafts.
- Gearing: the manual gives a 7.5 degree stepper behind a "7.5 / 120" gearbox, 0.06255 degrees per step and 5755 steps per output revolution (5755 x 2 = 11,510 half steps). The nominal 7.5 / 120 would give exactly 0.0625 degrees and 5760 steps; the manual's figures imply an effective ratio of about 119.9 (360 / 5755 = 0.06255). Use the manual's 5755 for step maths; the 5 step gap is the manual's own, not an error here.
- Mounting: four M3x6 screws attach the enclosure to the supplied L-bracket (the screws are sold with the bracket; the installation guide says to use a 2.5 mm hex key on them).
- Cable face (opposite the shaft face): USB type B, RJ45 EXT port, 2.1 mm centre-positive DC jack, four corner screws visible on that face.
- Shaft face: the shaft is not in the centre of the face (product photos show it off-centre).

## Bracket drawing (official)

The page links a drawing named `Mechanical-drawing-of-universal-brackets-2021.jpeg` showing the two universal brackets, both 5 mm thick and 88.84 mm tall with seven slots at 10.5 mm pitch and a narrower tab at the foot:

| | wide bracket | narrow bracket |
|---|---|---|
| width | 56.01 mm | 38.67 mm |
| slot length | 46.69 mm | 33.70 mm |
| foot tab width | 46.02 mm | 28.68 mm |
| slot field height | 72.05 mm | 72.05 mm |

## Not published

The cube's own mounting hole spacing and the shaft position on the shaft face appear in no vendor document, manual, drawing or search result. They have to be measured on the unit. The bracket's slots let the four screws sit at a range of positions, so the vendor never needed to state a hole pattern.

## Getting images out of the vendor PDFs without poppler

Headless Chrome (`--headless=new --screenshot` on a `file:///...pdf`) produced a blank page. Embedded images can be pulled out with Pillow instead: scan the PDF for objects with `/Subtype /Image`, take the raw bytes of `DCTDecode` streams as JPEG and `zlib.decompress` the `FlateDecode` RGB streams, then open them with `Image.open` or `Image.frombytes`. The drawings in the FocusCube manual are embedded this way.
