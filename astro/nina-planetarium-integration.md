# NINA planetarium integration (Stellarium)

Source: NINA `release/3.2.x` code. Confirmed by driving a real NINA 3.2 against a server emulating Stellarium's remote-control API.

- Framing "Coordinates from planetarium" with Stellarium makes plain-HTTP GETs to `/api/stelproperty/list?format=json` and `/api/objects/info?format=json`. The scheme is hard-coded `http://`; there is no TLS option.
- It reads `raJ2000` and `decJ2000` (degrees) and the object name from the info response.
- With nothing selected in Stellarium the info endpoint returns 404 and NINA 3.2 shows "Unable to acquire coordinates".
- NINA never pushes a slew or centre command to a planetarium; the transfer is one-way, planetarium to NINA.
- Plugins cannot add a planetarium type: the planetarium type is a closed enum.
