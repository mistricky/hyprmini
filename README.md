# minimize_window

Pseudo-minimize helper for Hyprland that parks windows in a special workspace and pops a Rofi menu to bring them back to wherever you are working.

## How it works
- The script looks at the workspace passed as its first argument (for example `special:magic`).
- `hyprctl clients -j | jq` is used to collect every window parked on that workspace and show them in a small Rofi list formatted as `window title — app class` with icons when available.
- Picking a window moves it back to the workspace you are currently on (`hyprctl dispatch movetoworkspacesilent`) and focuses it immediately.
- If you leave the menu without selecting anything nothing happens.

## Requirements
- Hyprland (the script shells out to `hyprctl`).
- `jq` (JSON filtering).
- `rofi` with `-dmenu` support so you get the picker UI.

## Installation
1. Copy `minimize_window` into a directory on your `PATH` (e.g. `~/.local/bin/`).
2. Make it executable: `chmod +x ~/.local/bin/minimize_window`.
3. Restart Hyprland or reload your config after adding the keybinds below.

## Hyprland configuration
`~/.config/hypr/hyprland.conf` already uses these bindings:

```
bind = $mainMod, H, movetoworkspacesilent, special:magic
bind = $mainMod, M, exec, minimize_window special:magic
bind = $mainMod, S, togglespecialworkspace, magic
```

- `SUPER+H` sends the focused window to the hidden `special:magic` workspace (the “minimize” action).
- `SUPER+S` shows that workspace if you want to inspect everything you have hidden.
- `SUPER+M` is the recall shortcut: it runs this script, shows the hidden windows, and drops the chosen one onto the workspace you are on right now.

If you prefer a different special workspace name, replace `magic` everywhere and pass the new name to the script: `minimize_window special:myhiddenws`. Without an argument the script uses a placeholder (`magic:YOUR_MAGIC_WS`), so you almost always want to pass an explicit workspace name.

## Everyday usage
1. Focus a window and press `SUPER+H` to hide it. Repeat for as many windows as you like; they will collect in the special workspace.
2. Whenever you need one back press `SUPER+M`, pick it from the Rofi menu, and it immediately jumps to your current workspace and gains focus.
3. Hit `Esc` or close the menu if you change your mind—nothing moves until you choose a window.

That is all you need for a simple Hyprland-friendly “minimize” flow without extra wayland protocols.
