# Filmstrip

**Every open window in one row.** Filmstrip is an Omarchy shell plugin that
shows all your windows, from every workspace and every screen, as a single strip
of live previews with app icons. Switch to one with a click or Enter, or drag it
onto a workspace to move it there without leaving where you are.

![Filmstrip showing open windows in one row, with the workspace strip below](preview.png)

## Features

- **One row, all windows.** Up to 10 windows always fit on screen, with cards
  shrinking as needed. With more, the row scrolls and follows the selection.
  The selected card is shown 10% larger.
- **Live previews** that keep each window's aspect ratio, with the **app icon**,
  name, title, and where the window lives (workspace and screen). Apps without
  an icon get a letter avatar.
- **Alt+Tab feel:** the window you used before the current one is preselected,
  so open Filmstrip and press Enter to jump back.
- **Workspace strip grouped by screen.** Drag a card onto a workspace, or press
  Alt+1..9, to move the window there. You stay where you are and Filmstrip stays
  open. Click a workspace to switch to it. Each slot shows the icons of the apps on it.
  When every workspace of a screen already has an app, that screen gets one
  extra empty slot (marked `+`). Dropping a window there creates the workspace
  on that screen.
- **Put windows together.** Drop a card onto another card and both share that
  card's workspace. Repeat for a third or fourth window.
- **Rearrange from the strip itself.** Drag a workspace tile onto another to
  swap their windows (across screens too), or hold Shift while dragging to
  merge them onto one workspace. Drag a single app icon from one
  tile to another to move just that window. Click an icon to switch to that
  window, middle-click to close it.
- **No gaps.** When a window closes (even with Filmstrip hidden) or after a
  move or swap, each screen's workspaces are packed: if one is left empty
  between used ones, the windows after it shift down to fill it, so the empty
  workspaces end up last. If you were looking at a workspace that shifted, the
  screen follows it. Windows never change screen. While Filmstrip is open the
  numbers stay put, so you can drop several windows on the same workspace; the
  gaps close when you leave it.
- **One app per workspace.** Every newly opened window starts on an empty
  workspace of its own screen, and the screen follows it. Dialogs and other
  floating windows stay with their app. Close the app while looking at it and
  you're back on the workspace you opened it from. Drag it onto another
  workspace whenever you want windows together.
- **Search as you type** by app, title or workspace (`ws3`). Every word has to match.
- Follows the active Omarchy theme and fonts.

## Requirements

- Omarchy 4 (Quattro) with `omarchy-shell`
- Hyprland with the Lua config (tested on 0.56.2)

No extra packages, no daemon, no sudo. Previews use Quickshell's built-in
screencopy. `node` is only needed to run the tests.

## Install

```bash
omarchy plugin add https://github.com/florinbaci/omarchy-filmstrip.git --enable
```

Then add a shortcut to `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + A", "Filmstrip", "omarchy-shell shell toggle io.github.florinbaci.filmstrip")
```

`SUPER + A` is free on a stock Omarchy bind set.

### Optional: open it by tapping Super alone

Hyprland 0.56 only fires a Super *release* binding with `ignore_mods = true`,
and that also fires after every Super+key combo. The snippet below opens
Filmstrip only when Super was tapped on its own: released within 400 ms with no
other key pressed in between. Add it to `~/.config/hypr/bindings.lua`:

```lua
local super_keycodes = { [133] = true, [134] = true }
local super_down_at = nil
local super_tap = false

hl.on("input.keyboard.key", function(keycode, time_ms, state)
  if super_keycodes[keycode] then
    if state == 1 then
      super_down_at = time_ms
      super_tap = false
    elseif super_down_at then
      super_tap = (time_ms - super_down_at) < 400
      super_down_at = nil
    end
  elseif state == 1 then
    super_down_at = nil
  end
end)

local function filmstrip_on_tap()
  if super_tap then
    hl.exec_cmd("omarchy-shell shell toggle io.github.florinbaci.filmstrip")
  end
end

hl.bind("SUPER + SUPER_L", filmstrip_on_tap, { release = true, ignore_mods = true, description = "Filmstrip" })
hl.bind("SUPER + SUPER_R", filmstrip_on_tap, { release = true, ignore_mods = true, description = "Filmstrip" })
```

## Use

| Key | Action |
| --- | --- |
| Left / Right, Tab / Shift+Tab, mouse wheel, Home / End | Move the selection |
| Enter, or click | Switch to the window (changes workspace if needed) |
| Drag a card (or an app icon in the strip) onto a workspace, or Alt+1..9 | Move the window there without following it |
| Drag a card onto another card | Put both windows on that card's workspace |
| Drag a workspace onto another in the strip | Swap the two workspaces' windows |
| Shift-drag a workspace onto another in the strip | Merge its windows into the other workspace |
| Click an app icon in the strip | Switch to that window |
| Click a workspace in the strip | Switch to that workspace |
| Delete, Ctrl+W, or middle-click | Close the window |
| Type | Search; Backspace, Ctrl+Backspace and Ctrl+U edit the search |
| Esc | Clear the search, or close Filmstrip |

To open Filmstrip with a search already filled in, for example from a script:

```bash
omarchy-shell shell toggle io.github.florinbaci.filmstrip '{"filter":"ws2"}'
```

### How the workspace strip is built

The strip groups workspaces by screen, left to right. It reads Hyprland's
workspace rules (`hyprctl workspacerules -j`), so if you bind workspaces to
screens (`hl.workspace_rule({ workspace = "5", monitor = "DP-2" })`), those
workspaces show up even while they're empty. Without rules, it shows the
workspaces that currently exist.

## Remove

```bash
omarchy plugin remove io.github.florinbaci.filmstrip
```

Then delete the shortcut (and the Super-tap snippet, if you added it) from
`~/.config/hypr/bindings.lua`. Filmstrip never edits your configuration itself.

## Development

- `Windows.js` holds the pure logic: collecting and sorting windows, search,
  row sizing, the workspace strip and keyboard movement. Run the tests with
  `node --test tests/`.
- `Filmstrip.qml` is the overlay.
- After editing, run `omarchy restart shell`. Logs are in
  `/run/user/$UID/quickshell/by-id/*/log.log`.

Inspired by [IkeA](https://github.com/ike-kavas/IkeA).

## License

MIT. See [LICENSE](LICENSE).
