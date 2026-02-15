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

```bash
hyprpm remove hyprscrolling
```

And then to install, simply run these on your terminal:

```bash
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

This dots also include a timetable that you can see when you toggle your cheatsheet. You would need a few dependecies for it to work. I copied almost 90% functionality from [this PR](https://github.com/end-4/dots-hyprland/pull/1887), so its not mine. 

To setup your calendar and sync with google calendar:

1. Install the required dependencies:

```bash
sudo pacman -S vdirsyncer khal python-aiohttp-oauthlib
```

2. Create `~/.vdirsyncer/config` like this:

```toml
[general]
status_path = "~/.calendars/status"

[pair personal_sync]
a = "personal"
b = "personallocal"
collections = ["from a", "from b"]
conflict_resolution = "a wins"
metadata = ["color"]

[storage personal]
type = "google_calendar"
token_file = "~/.vdirsyncer/google_calendar_token"
client_id = "your_client_id" # Replace here with your client_id
client_secret = "your_client_secret" # Replace here with your client_secret

[storage personallocal]
type = "filesystem"
path = "~/.calendars/Personal"
fileext = ".ics"
```

3. Login to [Google Cloud Console](https://console.cloud.google.com/)
4. Go to [Google Calendar API](https://console.cloud.google.com/apis/api/calendar-json.googleapis.com/credentials?project=gen-lang-client-0755611334) credentials page and grab your `client_id` and `client_secret` API's
5. Paste your API's into related places in your config file.
6. And then initiliaze your vdirsyncer: 

```bash
vdirsyncer sync
```

7. (?) Configure khal:

```bash
khal configure
```

8. (Optional) Auto-sync, run this command:
```bash
crontab -e
```
And enter this command inorder to sync your calendar every 5 minutes:

```
*/5 * * * * /usr/bin/vdirsyncer sync
```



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


