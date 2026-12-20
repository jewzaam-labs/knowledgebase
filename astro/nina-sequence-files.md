# NINA 3.2 sequence files (generating and checking them)

Facts observed against NINA 3.2.0.9001. Verify against the installed NINA before relying on them for a different version.

## Building a sequence file without hand-writing JSON

- Construct the tree with NINA's own sequencer classes (from `NINA.Sequencer.dll` in the install folder) and serialise with NINA's `SequenceJsonConverter`. Reading the file back through the same converter and re-saving gives a byte-identical file; this is the strongest check available without starting NINA.
- A full sequence (Start / Targets / End areas) loads through the sequencer's Load button. It is not a template for the template folder.
- Instruction types seen in 3.2: `Utility.MessageBox` (pauses until Continue is pressed; the pause itself was not tested), `Utility.Annotation`, `Focuser.MoveFocuserRelative` (property `RelativePosition`; whether the unit is focuser steps was not tested), `Platesolving.Center`, `Autofocus.RunAutofocus`, `Imaging.TakeManyExposures`.
- `TakeManyExposures` is a container: one child `TakeExposure` (`ExposureTime`, `Gain`, `Offset`, `ImageType`, `Binning`) plus a `LoopCondition` whose `Iterations` is the frame count. Gain `-1` means the camera default.
- Binning is a `BinningMode` object (`X`, `Y`). After copy/paste in the UI, later instructions can hold a `{"$ref": "<id>"}` to an earlier binning object instead of their own copy.
- A `DeepSkyObjectContainer` carries `Name` and `Target.TargetName`; the UI keeps them equal. Its `Target.InputCoordinates` is RA/Dec split into hours/minutes/seconds and sign/degrees/minutes/seconds. Coordinates only matter for instructions inside that container that use them (e.g. Center); the container does not slew by itself.

## Target and profile files

Observed on NINA 3.2.

- A target file is created by dragging a Deep Sky Object container from the Advanced Sequencer onto the Targets panel on the right. It is written to `Documents\N.I.N.A\Targets\<name>.json`. It is not a sequence: the "Save target set" icons write `.ninaTargetSet` and the "Save sequence" icon writes XML.
- The JSON is a serialized `DeepSkyObjectContainer`: `Target.TargetName`, `Target.PositionAngle`, and `Target.InputCoordinates` with `RAHours`, `RAMinutes`, `RASeconds`, `NegativeDec` (the declination sign is its own field), `DecDegrees`, `DecMinutes`, `DecSeconds`.
- A profile is `%LOCALAPPDATA%\NINA\Profiles\<guid>.profile`, XML in the namespace `http://schemas.datacontract.org/2004/07/NINA.Profile`. Relevant elements: `Id`, `Name`, `TelescopeSettings/FocalLength` (NaN when unset), `CameraSettings/PixelSize` (um), `FramingAssistantSettings/CameraWidth` and `CameraHeight` (px). The Framing Assistant size is the only sensor size NINA keeps in the profile.

## Image file pattern tokens

`$$TARGETNAME$$` (the target name of the enclosing container), `$$STARCOUNT$$` and `$$HFR$$` (HFR only when HFR detection is on in NINA's options) are listed in the NINA token list; tokens are case-sensitive. NINA shows a live preview of the resulting file name in the imaging options. Sources: <https://gist.github.com/TaylorBurnham/e1c66000b2ccf335eba89d40a4d82203>, <https://app.astrobin.com/forum/topic/128077/fit-filename-in-nina>.

## Sun altitude waits and loops

Observed on NINA 3.2.0.9001.

- "Wait if Sun Altitude" (`WaitForSunAltitude`) waits WHILE its comparison is true (comparator 1 is `<`, 3 is `>`), so waiting for the Sun to rise above X uses `< X`.
- "Loop until Sun Altitude" (`SunAltitudeCondition`) ends its container when the comparison becomes true. A container loops until ANY condition is false, so pair it with Loop for iterations 1 or the instruction repeats. The Sun altitude condition is checked about every 5 s and cancels the running instruction. If the sequence starts with the Sun already past the end altitude the container is skipped.

## Simulator camera

- The simulator camera (Equipment > Camera > Setup, image mode Random, Mean and StdDev) has brightness that is fixed and does not follow exposure. Values above 65535 wrap (Mean 65535 with StdDev 100 reads about 33000, Mean 100 with the default StdDev reads about 10000), so lower StdDev to produce saturated or very dim frames. The Mean persists across restarts. The Manual filter wheel can show a modal "Please change to filter X" dialog on a filter change.

## Sky flats in sequences

Observed on NINA 3.2.0.9001.

- NINA's Sky Flat exposure search bisects with up to about 20 frames and takes about 3.8 min at a 10 s maximum exposure when it fails. It stops the whole run as soon as the exposure it predicts for the target histogram leaves min..max ("Predicted exposure X is longer than Y - Stopping", WARNING from `SkyFlat.cs`). This happens right at the window edge when the sky is only just bright enough; starting it when a test frame has reached the target avoids a 2-flat set. Its mean histogram band is target*(1 +- tolerance) of 2^bits.

## UI automation

The content of NINA's tab pages is not exposed to Windows UI Automation (the raw tree shows only the tab headers), so docked plugin panels cannot be driven or read by UIA. Workaround that worked: open a pop-out window of the same view model from the plugin when an environment variable is set, and drive that. The docked rendering can then only be checked by screenshot.
