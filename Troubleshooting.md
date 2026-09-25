# Troubleshooting

### Tript didn't start recording when I launched my game

- Check that **Settings > Games > Automatically record recognized games when they launch** is on, and that the game doesn't have **Auto-record on launch** set to *Never* under *Customize for this game*.
- If it's not a supported game, add it as a [custom game](Games#adding-a-custom-game). Automatic game detection has only been tested with Steam so far.
- On Linux, games running as native Wayland windows outside Steam, Heroic and Lutris can't be noticed. Add them as a custom game. See [Linux](Linux#games-tript-finds).

### The Record button is greyed out

**Settings > Capture > Capture method** is set to *Game window* and no game is running. Start the game, or set the capture method to *Automatic* or *A specific monitor* to record your desktop.

### My recording is black

Another app, usually OBS, may be capturing the same game. See the **Streamer** page in Tript: it explains the clash and how to share the game picture with OBS instead.

> **On Linux.** There is no Streamer page. Check that you answered your desktop's screen-share prompt, or pick the screen again with **Settings > Capture > Choose a different screen**.

### No bookmarks or highlights appeared

- Only supported games get automatic bookmarks. See [Games](Games).
- Check the top bar for a model message. *Model error* means the detection model failed to download or load. Restart Tript to try again.
- Highlights *while you play* need a replay buffer mode. In *Session* mode, use **Create highlights** on the session afterwards. See [Recording Modes](Recording-Modes-and-the-Replay-Buffer).
- Detection is tuned for 16:9 screens and English game text. Other aspect ratios and languages may miss events.

### A hotkey doesn't work

- If Tript said it *could not register* the hotkey, another program already uses it. Pick another combination in **Settings > Hotkeys**.
- The bookmark hotkey only works while recording, and not in *Replay buffer only* mode.
- The Quick clip hotkey needs a replay buffer mode.
- On Linux, hotkeys depend on your desktop. See [Linux](Linux#hotkeys).

### Tript doesn't start on Linux

Tript shows a message naming what's missing, usually OBS Studio, WebKitGTK or a GStreamer plugin. Install it from your distribution; the packages are listed on [Linux](Linux#install).

### Player keys don't do anything

A button, slider or text box probably has keyboard focus. Click on the video and try again. See [Keyboard Shortcuts](Keyboard-Shortcuts#in-the-player).

### I deleted something by mistake

Check the **Trash** tab in the Library. Items stay there for a day by default. See [Trash and Storage](Trash-and-Storage).

### "Not connected" or "missing its launch key"

The window lost contact with Tript's background process. Close the window and open Tript again from the tray or `Tript.exe`. If it keeps happening, send us your logs.

### Getting help

Open **Settings > General > Diagnostics > Open log folder** (on Linux, `~/.local/state/Tript/logs`) and include the latest log when you report a problem on the [Discord](https://discord.gg/G4DR3Meumn). Say which game you were playing, your graphics card, and what you expected to happen.
