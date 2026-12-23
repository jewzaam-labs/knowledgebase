# NINA planetarium integration (Stellarium)

Source: NINA `release/3.2.x` code. Confirmed by driving a real NINA 3.2 against a server emulating Stellarium's remote-control API.

- Framing "Coordinates from planetarium" with Stellarium makes plain-HTTP GETs to `/api/stelproperty/list?format=json` and `/api/objects/info?format=json`. The scheme is hard-coded `http://`; there is no TLS option.
- It reads `raJ2000` and `decJ2000` (degrees) and the object name from the info response.
- With nothing selected in Stellarium the info endpoint returns 404 and NINA 3.2 shows "Unable to acquire coordinates".
- NINA never pushes a slew or centre command to a planetarium; the transfer is one-way, planetarium to NINA.
- Plugins cannot add a planetarium type: the planetarium type is a closed enum.

## Rotation and Host header (verified in NINA source tag `Version-3.2`)

- `FramingAssistantVM` `SetCoordinates` sets `RectangleRotation` from the DSO position angle before it asks the planetarium for a rotation. Stellarium supplies no position angle (0), so "Coordinates from planetarium" resets the framing rotation to 0. A server cannot make NINA keep the user's existing rotation.
- `Stellarium.cs` `GetRotationAngle` reads `/api/stelproperty/list` property `Oculars.selectedCCDRotationAngle`, and only when `Oculars.enableCCD.value` is true. `ParseRotationAngle` returns `(360 - a) mod 360`, so NINA's rotation is `R mod 360` and for a position angle `PA` the server must send `(360 - PA) mod 360`.
- With `Oculars.enableCCD` true, NINA takes the coordinates from `/api/main/view` instead of `/api/objects/info`. The response field is `{"j2000":[cos(dec)cos(ra), cos(dec)sin(ra), sin(dec)]}` (unit vector).
- NINA's client sends the configured host as the `Host` header. A server that enforces a `Host` allow-list on its write endpoint must include its own public name, or posts from a browser at that name get 403 (seen: a viewer served at a custom domain was refused until its name was added to the allow-list).
