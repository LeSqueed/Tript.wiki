# Keyboard Shortcuts

## Global hotkeys (work in-game)

These work anywhere, even while a game has focus.

| Default | Action | Notes |
|---|---|---|
| `Ctrl+F9` | Start / stop recording | |
| `Ctrl+F10` | Bookmark this moment | Only while recording. Not available in *Replay buffer only* mode. If automatic highlights are on, a highlight is saved around this moment too |
| `Ctrl+F7` | Quick clip | Saves the last 30 seconds as a highlight. Needs a replay buffer mode |

Change them in **Settings > Hotkeys**:

![Hotkey settings](images/settings-hotkeys.png)

- Click a box, then press the key combination you want. `Esc` cancels, and `Backspace` clears the hotkey.
- Every hotkey needs at least one of `Ctrl`, `Shift`, `Alt` or `Win`.
- Two actions can't share a hotkey.
- **Quick clip length** sets how many seconds the Quick clip hotkey saves. It can't be longer than your replay buffer.
- **Enable global hotkeys** turns them all off at once, for example if they clash with a game.

If Tript says it *could not register* a hotkey, another program already uses that combination. Pick a different one.

> **On Linux.** On KDE Plasma and GNOME 48 or newer, your desktop assigns the keys and **Change shortcuts…** opens its settings. On sway, hotkeys only work while an X11 or XWayland window has focus. `Win` is the Super key. See [Linux](Linux#hotkeys).

> **Two things called Quick clip.** The `Ctrl+F7` hotkey saves the last few seconds while you play. The **Quick clip (`M`)** button in the player marks 10 seconds around where you are in a recording you're watching.

## In the player

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `Left` / `Right` | Back / forward 5 seconds (hold to repeat) |
| `Shift+Left` / `Shift+Right` | Previous / next item in the [playlist](Playlists) |
| `M` | Quick clip: mark 10 seconds around where you are |
| `I` | Set clip start |
| `O` | Set clip end |
| `B` | Add a bookmark (sessions only) |
| `F` | Favourite / unfavourite |
| `Delete` | Move to trash |
| `Esc` | Clear a start you just set; otherwise go back |

These keys do nothing while a dialog is open, while you're typing in a text box, or while you hold `Ctrl`, `Alt` or `Win`. If a key seems dead, click on the video or an empty spot first. Focus may be on a button, slider or dropdown.

## Mouse on the timeline

| Do this | To |
|---|---|
| Click the video | Play / pause |
| Click the timeline | Jump there |
| Scroll the wheel on the zoomed timeline | Zoom in / out |
| Drag the zoomed timeline | Pan |
| `Shift+click` the zoomed timeline | Move the view to that point |
| Drag a clip box, or its edges | Move it, or trim it |
| Click a clip box | Select it and loop it |
| Click a bookmark dot | Jump to it |

## Elsewhere

- **Settings**: `Left` / `Right` move between the settings tabs.
- **Renaming a video**: `Enter` saves, `Esc` cancels.
- **Confirmation dialogs**: `Esc` cancels.

## Related

- [Reviewing Highlights](Reviewing-Highlights)
- [The Player and Making Clips](The-Player-and-Making-Clips)
