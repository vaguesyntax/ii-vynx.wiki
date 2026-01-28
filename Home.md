<div align="center">
    <h1>～ ii-vynx wiki ～</h1> 
</div>

This wiki showes how you can implement built-in functionalities to your setup. Do changes at your own risk. If you really think there is a bug or a problem in my dots or in my hyprscrolling plugin, please open a Github Issue or contact me on Discord. Please use [original dots](https://github.com/end-4/dots-hyprland) for a more stable hyprland dots.

<div align="center">
   <h1>～ hyprscrolling implementation (wip) ～</h1>
</div>

Hyprscrolling introduces a horizontal, scroll-based tiling model inspired by Niri. Instead of shrinking and resizing windows (which makes them hard to work with) as more are added, windows are placed side by side and navigated by scrolling. 

<div align="center">
   <h2>＊ installation ＊</h2>
</div>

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

<div align="center">
   <h2>＊ usage ＊</h2>
</div>

After installing the plugin, go to:
`ii settings → Interface → Overview`

Enable the **Hyprscrolling implementation** option. This switches the overview’s window action handling to use scroll-based layout logic instead of traditional tiling behavior. **(WIP)** And you can also select `scrolling` overview style to have a Niri-like scrollable overview. 

<div align="center">
   <h1>～ known issues and limitations ～</h1>
</div>

Please refer to [this wiki page](https://github.com/vaguesyntax/ii-vynx/wiki/Known-Issues-and-Limitations) to see the details of known issues about this repo and limitations of hyprscrolling plugin implementation


<div align="center">
   <h1>～ timetable ～</h1>
</div>

This dots also include a timetable that you can see when you toggle your cheatsheet. You would need a few dependecies for it to work. I copied almost 90% functionality from [this PR](https://github.com/end-4/dots-hyprland/pull/1887), so its not mine. You can follow instructions on how to setup the timetable and sync it with google calendar [here](https://danklinux.com/docs/dankmaterialshell/calendar-integration)

<div align="center">
   <h1>～ notes ～</h1>
</div>

The notes widget in the overlay now supports multiple tabs. You can add and edit the tabs with the existing buttons in the widget. To delete any tab, use `SHIFT+DELETE` key combination.

After updating or switching to this version, your existing notes may appear missing. Do not worry, your notes are not deleted. They are still stored locally and can be restored manually. To restore your notes:

1. Navigate to following directory: `~/.local/state/quickshell/user`
2. Copy the content of `notes.txt`
3. Paste the copied content into the `content field` of any tab inside `notes.json`

After that you can delete the old `notes.txt` file, its not used anymore.


<div align="center">
   <h1>～ credits ～</h1>
</div>

**[end-4](https://github.com/end-4): Creator of illogical-impulse, alien**

**[ii](https://github.com/end-4/dots-hyprland): A perfect hyprland dots in material-3 style**

**[Quickshell](https://quickshell.org/): Qt-Quick based widget system for hyprland**

**[Hyprland](https://hypr.land/): Loves-to-crash wayland compositor**


