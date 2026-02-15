While the hyprscrolling implementation is usable for daily usage, it is not completely bug-proof.

### Moving and resizing windows

Window resizing glitches wen windows are moved or resized with built-in hyprland functions (holding `SUPER` and left click to move, right click to resize). To avoid issues you should use plugin keybinds or scrolling overview style to move windows across workspaces. And this will unlikely to be fixed or properly implemented.

**NOTE:** I hope scrolling layout will be natively supported with [this PR](https://github.com/hyprwm/Hyprland/pull/12890). And all of the problems related to hyprscrolling plugins wil be fixed.

### Multi-Monitor Setups

Almost every change or rework made in this repo mainly focuses on supporting workspace-binded multi-monitor usage. This means:
- 1-10 -> binded to 1st monitor,
- 11-20 -> binded to 2nd montior and so on..

This kind of usage simplies the workspace logic, avoids workspace conflicts and makes scrolling layout and overview behavior more consistent, which is why its the main focus of this repo.

Other workflows are technically possible but they are not in the main focus and will likely to have unstable use cases.

To have a workspace-binded multi-monitor setup, you can use:
- [hyprsome](https://github.com/sopa0/hyprsome) plugin, (deprecated, but still functional and personally used)
- [split-monitor-workspaces](https://github.com/Duckonaut/split-monitor-workspaces) plugins inorder to achieve this. (Reported as having unstable use-cases)

After binding your workspaces to monitors, you should enable the “Use workspace map” option on the relevant components (such as Workspaces and Overview).

Then, configure your workspaceMap according to your setup:
- Use [0, 10] if your workspaces are bound like 1–10, 11–20
- Use [0, 5] if your workspaces are bound like 1–5, 6–10, etc.

### Reseting your config file

When a new option is added or an existing one is modified in config.json, you may need to reset your local config file to see the changes. This is a known limitation and is unlikely to be fixed due to how config files work.

This happens because if an array or structure is changed upstream it cannot be automatically updated in your local config. Since your config is user-owned and editable, automatic merging could override your custom settings.

You do not need to reset your config every time you update the dots. In most cases this will not be necessary. Only reset your config if you notice that new options are missing in the settings app or inside your config.json. Or some missing parts in your shell like some components on the bar.

**IMPORTANT**: Resetting your config will **restore all values to their defaults** meaning your current settings will be lost. Always **backup your config file** manually before resetting.

To reset your config:

1. Kill the current Quicskhell instance: `pkill qs`
2. Delete your `config.json` file.
3. Restart your shell with `SUPER+CTRL+R`.

### Desync in lyrics with spotify

You may face some desync issues with lyrics if you have enabled `crossfade` feature in spotify settings. You have to disable the `crossfade` feature to fix the desync issue in lyrics. Its unlikely to be fixed because its 90% related to spotify's `player.position` handling.

### Not so rare hyprland crashes

Unfortunately Hyprland loves to crash whenever it sees an oppurtinity. If Hyprland crashes and you can identify a reproducible cause related to this plugin, please consider opening an issue in the hyprscrolling plugin repository. This would be greatly appreciated.
