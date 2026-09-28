# Games

## Supported games and other games

A **supported game** comes with a detection model. Tript recognises it when it starts, records it, and bookmarks and clips your moments automatically. [Supported Games](Supported-Games) lists them.

Any other game can be added as a **custom game**. Tript will recognise it and record it, but it can't detect events in it, so you get full recordings, your own bookmarks and clips, but no automatic bookmarks or highlights.

Settings for both live in **Settings > Games**.

![Games settings](images/settings-games.png)

**Automatically record recognized games when they launch** is the master switch for automatic recording. Turn it off if you'd rather press Record yourself every time.

## Adding a custom game

Tript may offer to add a game for you. When an app it doesn't know goes fullscreen, a message asks whether to **Add as custom game** or **Ignore**. Ignored apps won't be suggested again; you can undo that in the **Ignored applications** list at the bottom of the Games page.

To add a game yourself:

1. Click **Add custom game**.
2. Search for the game under **Find game** and pick it from the results.
3. Fill in the **Executable path**: the full path to the game's `.exe`. **Browse** helps you find it.

![Adding a custom game](images/custom-game-editor.png)

> **On Linux.** Tript also notices games from Steam, Heroic and Lutris, and any game running fullscreen in an X11 or XWayland window. The executable can be a Linux program, or the game's `.exe` inside its Proton or Wine prefix. See [Linux](Linux#games-tript-finds).

The path has to be the program that actually runs the game, not a launcher. For many Unreal Engine games that's the long `...-Win64-Shipping.exe` file deep inside the install folder. But ideally Tript will detect the game without any manual actions.

## Customize for this game

Each game has a **Customize for this game** section that overrides your global settings for that game only. Leave a field empty (it shows *global*) to use the normal setting. A *modified* marker shows which games have overrides.

| Override | Use it to |
|---|---|
| **Recording mode** | Use a different [recording mode](Recording-Modes-and-the-Replay-Buffer) for this game |
| **Auto-record on launch** | Always or never record this game automatically, whatever the global switch says |
| **Capture** | Force game capture or display capture if the default doesn't work with this game |
| **FPS** | Record this game at a different frame rate |
| **Encoder**, **Quality** | Advanced: a different encoder or quality level for this game |
| **Before (s)**, **After (s)** | Different highlight lead-up and run-out for this game |

**Reset overrides** puts a game back on your global settings.

> **On Linux.** Game capture needs obs-vkcapture. Without it, Tript records the screen. See [Linux](Linux#recording-the-game-only).

## Requesting support for a game

Every game in the list shows whether it's supported. A supported game has a **Supported** tag, and Tript downloads and updates its detection model by itself. If a download fails, a **Download model** button lets you try again. A game with no detection model yet has a **Request this game** button instead. Requests help decide which game gets support next. More votes does not always guarantee it will be the first to support however.

A request sends some information about your install, such as an install ID and your IP address. It's used to stop people spamming the server, not to identify users.

## Related

- [Recording Modes and the Replay Buffer](Recording-Modes-and-the-Replay-Buffer)
- [Troubleshooting](Troubleshooting)
