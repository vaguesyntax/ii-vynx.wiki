While the hyprscrolling implementation is usable for daily usage, it is not completely bug-proof.

### Known bugs

- Empty media widget on overlay, still WIP.
- Lyrics sometimes desync with the media, toggle the media to fix it. Working on it.
- Deleting notes tabs deletes the wrong index, dont delete any of your tabs for now.

### Moving and resizing windows

Window resizing glitches wen windows are moved or resized with built-in hyprland functions (holding `SUPER` and left click to move, right click to resize). To avoid issues you should use plugin keybinds or scrolling overview style to move windows across workspaces. And this will unlikely to be fixed or properly implemented.

### Multi-Monitor Setups

Almost every change or rework made in this repo mainly focuses on supporting workspace-binded multi-monitor usage. This means:
- 1-10 -> binded to 1st monitor,
- 11-20 -> binded to 2nd montior and so on..

This kind of usage simplies the workspace logic, avoids workspace conflicts and makes scrolling layout and overview behavior more consistent, which is why its the main focus of this repo.

Other workflows are technically possible but they are not in the main focus and will likely to have unstable use cases.

To have a workspace-binded multi-monitor setup, you can use:
- [hyprsome](https://github.com/sopa0/hyprsome) plugin, (deprecated, but still functional and personally used)
- [split-monitor-workspaces](https://github.com/Duckonaut/split-monitor-workspaces) plugins inorder to achieve this.

After binding your workspaces to monitors, you should enable the “Use workspace map” option on the relevant components (such as Workspaces and Overview).

Then, configure your workspaceMap according to your setup:
- Use [0, 10] if your workspaces are bound like 1–10, 11–20
- Use [0, 5] if your workspaces are bound like 1–5, 6–10, etc.

### Reseting your config file

After an option gets added or tweaked to config.json, you may have to reset your config file inorder to see the effect on your side. (It's a known issue and unlikely to be fixed because of the nature of config files). 

You don't have to reset your config every time you update the dots (actually you don't have to reset your config in most cases, but do this only if its necessary), but you should update it when you don't see new options in the settings app (or config.json file).

**IMPORTANT**: Resetting your config will **completely default your config option values**, it means that **your config options will be gone**. **Backup your config file** mannually **before** resetting your config file.

To reset your config, simply kill the existing quickshell instance with `pkill qs`, delete your config.json file and restart the shell with `SUPER+CTRL+R`.

### Rare hyprland crashes

Unfortunately Hyprland loves to crash whenever it sees an oppurtinity. If Hyprland crashes and you can identify a reproducible cause related to this plugin, please consider opening an issue in the hyprscrolling plugin repository. This would be greatly appreciated.
