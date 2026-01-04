<div align="center">
    <h1>～ ii-vynx wiki ～</h1> 
</div>

This wiki showes how you can implement built-in functionalities to your setup. Do changes at your own risk. If you really think there is a bug or a problem in my dots or in my hyprscrolling plugin, please open a Github Issue or contact me on Discord. Please use [original dots](https://github.com/end-4/dots-hyprland) for a more stable hyprland dots.

<div align="center">
   <h1>～ hyprscrolling implementation (wip) ～</h1>
</div>

Hyprscrolling introduces a horizontal, scroll-based tiling model inspired by Niri. Instead of shrinking and resizing windows (which makes them hard to work with) as more are added, windows are placed side by side and navigated by scrolling. 

### Installation:

You have to use my hyprscrolling plugin inorder to make shell run commands and communicate with plugin's dispatchers. Official hyprscrolling plugin should work in hyprland layout, but It will not react to shell actions like moving windows etc. 

First, you have to delete the old hyprscrolling plugin if you have one:

```
hyprpm remove hyprscrolling
```

And then to install, simply run these on your terminal:

```
hyprpm add https://github.com/vaguesyntax/hyprscrolling
hyprpm enable hyprscrolling
```

This installs hyprscrolling plugin and enables it, but you also have to set your hyprland layout to `scrolling` to change it to scrollable layout.

**Please follow instructions on my [plugin repo](https://github.com/vaguesyntax/hyprscrolling) to properly configure hyprland settings and your keybinds.**

### Usage:

After installing the plugin, go to:
`ii settings → Interface → Overview`

Enable the **Hyprscrolling implementation** option. This switches the overview’s window action handling to use scroll-based layout logic instead of traditional tiling behavior. **(WIP)** And you can also select `scrolling` overview style to have a Niri-like scrollable overview. 

### Known Issues and Limitations:

While the hyprscrolling implementation is usable for daily usage, it is not completely bug-proof.

Current limitations are:
- Window resizing glitches when windows are moved or resized with built-in hyprland functions. You have to use plugin keybinds or scrolling overview style to move windows.
- Rare hyprland crashes, please report when you face with one.
- Tested only on dual-monitor setup.

If you do _very important things_ on your pc, consider disabling hyprscrolling plugin.

### Multiple monitor setup

Almost every change/rework made in this repo mainly supports workspace-binded multi-monitor usage. This means:
- 1-10 -> 1st monitor
- 11-20 -> 2nd monitor and so on..

This kind of usage simplifies workspace logic, avoids workspace conflicts, and makes scrolling / overview behavior consistent, which is why its the main focus of this repo.

Other workflows are _technically possible_ but they are not in the main focus. You can use [hyprsome](https://github.com/sopa0/hyprsome) (deprecated but still works) or [split-monitor-workspaces](https://github.com/Duckonaut/split-monitor-workspaces) inorder to achieve this.


<div align="center">
   <h1>～ timetable ～</h1>
</div>

This dots also include a timetable that you can see when you toggle your cheatsheet. You would need a few dependecies for it to work. I copied almost 90% functionality from [this PR](https://github.com/end-4/dots-hyprland/pull/1887), so its not mine. You can follow instructions on how to setup the timetable and sync it with google calendar [here](https://danklinux.com/docs/dankmaterialshell/calendar-integration)

<div align="center">
   <h1>～ credits ～</h1>
</div>

**[end-4](https://github.com/end-4): Creator of illogical-impulse, alien**

**[ii](https://github.com/end-4/dots-hyprland): A perfect hyprland dots in material-3 style**

**[Quickshell](https://quickshell.org/): Qt-Quick based widget system for hyprland**

**[Hyprland](https://hypr.land/): Loves-to-crash wayland compositor**


