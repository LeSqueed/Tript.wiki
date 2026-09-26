# Linux

Tript runs on Linux as well as Windows. Most of this guide applies to both. This page covers what is different on Linux: installing, sharing your screen, hotkeys and a few features that only exist on Windows.

## Install

1. Install the packages Tript uses from your distribution:
   - **Debian / Ubuntu:** `obs-studio libwebkit2gtk-4.1-0 gstreamer1.0-plugins-good ffmpeg`. If your Ubuntu's `obs-studio` is older than 30.1, use the [OBS PPA](https://obsproject.com/kb/linux-installation).
   - **Fedora:** `obs-studio webkit2gtk4.1 gstreamer1-plugins-good ffmpeg` (OBS and ffmpeg from RPM Fusion).
   - **Arch:** `obs-studio webkit2gtk-4.1 gst-plugins-good ffmpeg`.
2. Download `Tript-<version>-linux-x64.tar.gz` from the [Releases page](https://github.com/LeSqueed/Tript/releases/latest) and unpack it.
3. Run `./install.sh` in the unpacked folder. Tript is installed for your user and added to your application menu, and the installer lists anything that is still missing.

To remove Tript, run `./install.sh --uninstall`. Your recordings and settings are kept.

If Tript can't start because something is missing, it shows a message saying what.

## What's different from Windows

| On Windows | On Linux |
|---|---|
| Tray icon, hide to tray, *Start hidden in the tray* | No tray icon. Keep the window open or minimized while you play. Closing the window exits Tript, and a running recording is stopped and saved first. |
| **Start with Windows** | Not in Tript's settings. Use your desktop's own autostart settings to start Tript when you log in. |
| **Streamer** tab, sharing the game picture with OBS | Not available. OBS on Linux can capture the game itself at the same time as Tript. |
| Updates install with **Restart & update** | Tript tells you when a new version is out and links to its release page. Download it and run `install.sh` again. |
| Windows notifications | Your desktop's notifications. |

## Sharing your screen

On Wayland, the desktop decides what apps may record. The first time you record, your desktop asks which screen to share. Tript remembers your choice, so it only asks once.

To pick another screen, open **Settings > Capture** and press **Choose a different screen**. The next recording asks again. You can't change it while a recording is running.

## Recording the game only

By default Tript records the whole screen, including notifications and anything else on top of the game. To record just the game:

1. Install [obs-vkcapture](https://github.com/nowrep/obs-vkcapture).
2. In Steam, open the game's **Properties** and set its **Launch options** to `obs-gamecapture %command%`.
3. Restart Tript and the game.

If the game already starts through your own script or gamescope, put `obs-gamecapture` in front of it, as in `obs-gamecapture ~/.local/bin/my-launcher.sh %command%`. Tript picks out the game itself.

Tript waits up to two minutes for a game started this way to show its first frame. A game started without `obs-gamecapture` is recorded from the screen straight away. If obs-vkcapture isn't installed, Tript records the screen even when **Game window** is chosen as the capture method.

## Games Tript finds

Tript notices games installed through **Steam**, **Heroic** (Epic and GOG) and **Lutris**, including games running through Proton or Wine. It also notices any other game that runs fullscreen in an X11 or XWayland window.

Games that run as native Wayland windows and aren't in one of those libraries can't be noticed. Add them yourself as a [custom game](Games#adding-a-custom-game). The executable can be a Linux program, or the game's `.exe` inside its Proton or Wine prefix.

## Hotkeys

How global hotkeys work depends on your desktop:

- **KDE Plasma, and GNOME 48 or newer:** the desktop manages them. It asks you to confirm Tript's shortcuts the first time, and it decides the keys. **Settings > Hotkeys** shows the keys your desktop assigned. **Change shortcuts…** opens the desktop's shortcut settings, where your desktop offers it.
- **sway and other wlroots desktops:** hotkeys only work while an X11 or XWayland window has focus, such as a game running through Proton.
- **X11 sessions:** hotkeys work as on Windows.

If none of these apply, **Settings > Hotkeys** says hotkeys aren't available.

## HDR

A game captured through obs-vkcapture (see [Recording the game only](#recording-the-game-only)) that runs in HDR itself is recorded in 10-bit HDR.

When Tript records the screen and your desktop is in HDR mode, recordings are labelled HDR when they stop, so they play back with the right brightness and colours. They are 8-bit, so smooth gradients may show some banding.

## Where things are

| What | Where |
|---|---|
| Recordings | Your Videos folder, `~/Videos/Tript` by default. You can change it in **Settings > Storage**. |
| Settings | `~/.config/Tript` |
| Logs | `~/.local/state/Tript/logs`, also opened by **Settings > General > Diagnostics > Open log folder** |
| Detection models | `~/.local/share/Tript/models` |

## Known limits

- Linux support is new, and has mainly been tested on AMD graphics. NVIDIA and Intel encoders are untested on Linux.
- Please report anything that looks wrong on the [Discord](https://discord.gg/G4DR3Meumn), with your distribution, your desktop and the latest log.

## Related

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
