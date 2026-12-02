# Changelog

## 1.3.2 (2026-12-01)

### Fixed

- The Recent window no longer captures the keyboard. Opening it could swallow movement and ability keys until you pressed Escape (which also closed the window). Recent is a HUD: Escape does not close it. Hide it from Options or the Recent window menu.
- Escape in combat no longer queued Recent to hide after combat, which is why the window could disappear on its own.


## 1.3.1 (2026-12-01)

### Added

- Right-click the Recent window title to clear Recent sightings (not the main list). The first click asks you to right-click again; a second click within 5 seconds clears them, otherwise the title reverts. Hiding the window cancels a pending clear.
- Right-click a Recent row for **Add Note** or **Edit Note**, in or out of combat. Right-clicking the window (not a row) still opens only the window options.
- `/iff debug mem` (see `DEBUG.txt`) forces a garbage collection, then prints IFF's addon memory and the list-size estimate so you can confirm the Options footer figure returns to normal.

### Changed

- The note editor's bottom row is cleaner: the character counter sits at the left, and a short hint ("Enter: new line · Esc: cancel") stops at the Save button. "An empty note clears it" is on the Save button's tooltip, not in the hint.
- Memory use is tighter: expired toast/chat/alert throttle entries are pruned, Options uses a single memory-footer ticker (cancelled when the menu closes), and several refresh paths allocate less leftover garbage. This is not a leak — addon memory can still rise after opening Options until the game collects garbage.
- The README no longer talks about the addon's old name; leftover SavedVariables from that name are still imported quietly if present.

### Fixed

- Pressing Escape to open the Game Menu no longer triggers "IFF has been blocked from an action only available to the Blizzard UI." IFF windows close with their own Escape handling. The Nuke confirmation is IFF's own small dialog (type `NUKE` to enable Accept); IFF no longer uses Blizzard's popup system or the shared Escape-frame list.

## 1.3.0

First published release. A personal Friendly / Hostile / Kill on Sight list for WoW: Forever, with `/iff`.

- Designations: Friendly, Hostile, and Kill on Sight (KOS). Anyone can be listed; same-faction players can only be Friendly or Hostile.
- Kill and death tracking when IFF detects a kill (opposing faction only). Auto-add unlisted enemies you kill or who kill you (optional; off in instances/BGs unless enabled).
- Nearby toasts and a KOS alert sound (with volume) when a listed player is close. Optional chat line when their nameplate appears.
- **Targeting You** on the main list and in the Recent window when a listed player is targeting you.
- List window with columns (name, race, class, level, guild, status, kills, deaths), sort, optional split-by-faction, notes, and a target-button row plus target-frame menu entries.
- Recent Players window: latest sightings, click-to-target, lock / click-through, and a cap on how many sightings are shown and stored.
- Minimap button, Options (toasts, KOS sound and volume, scanning, sizes, and more), a memory footer in Options, and **Nuke the List...** to wipe stored players while keeping settings.
