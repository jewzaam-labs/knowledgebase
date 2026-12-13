# Discord Developer Portal and Client UI Quirks

Observed while building a Discord bot and agent runner on Windows 11 (2026-12).
UI paths are as seen then; Discord renames menus without notice.

## Making an application private

Turning "Public Bot" off fails with "Private application cannot have a default
authorization link" while the application still has the default install link.
Set Installation > Install Link to None first, then turn "Public Bot" off.

## Copying your own user ID

- Developer Mode is under User Settings > Developer, not under Advanced.
- In the Windows app, "Copy User ID" for yourself is reached by left-clicking
  your own name (the profile card), not from a right-click menu.
