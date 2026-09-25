# Getting Started

## Install

1. Download the latest release from the [Releases page](https://github.com/LeSqueed/Tript/releases/latest).
2. Unzip it anywhere you like.
3. Run `Tript.exe`.

You need Windows 10 or later. Everything Tript needs, including its recording engine, is in the download. There is nothing else to install.

> **On Linux.** Download the Linux file instead, run `install.sh`, and install a few packages from your distribution. [Linux](Linux) walks through it.

## First launch

Tript opens on the **Library**, which is empty until you record something.

![An empty library on first launch](images/first-run-empty-library.png)

You don't have to press anything. Start a supported game and Tript starts recording on its own. When you quit the game, it stops and saves. If you'd rather start by hand, press **Record now** or **Record** in the top right.

The first time you play a supported game, Tript downloads that game's detection model. You'll see its progress in the top bar ("Downloading model…", then a percentage). Detection starts working as soon as the download finishes.

## While you play

The top bar shows a red dot, the time recorded so far and a **Stop** button.

![The recorder bar while recording](images/recorder-bar-recording.png)

You can keep Tript hidden while you play. It keeps recording from the tray (see [Tray, Startup and Updates](Tray-Startup-and-Updates)). To act without leaving the game, use the global hotkeys:

> **On Linux.** There is no tray, so keep the window open or minimized. How the hotkeys behave depends on your desktop; see [Linux](Linux#hotkeys).


| Hotkey | What it does |
|---|---|
| `Ctrl+F9` | Start or stop recording |
| `Ctrl+F10` | Drop a bookmark at this moment |
| `Ctrl+F7` | Save the last 30 seconds as a clip (needs the replay buffer) |

You can change these in **Settings > Hotkeys**. See [Keyboard Shortcuts](Keyboard-Shortcuts).

## After you play

Your recording appears at the top of the Library under **Recent sessions**. Open it to watch, then use **Review highlights** to go through the moments Tript picked out. [Reviewing Highlights](Reviewing-Highlights) walks through it.

By default, recordings are saved to `Videos\Tript` (`~/Videos/Tript` on Linux). You can change this in **Settings > Storage**.

## Related

- [Sessions, Clips and Highlights](Sessions-Clips-and-Highlights)
- [Recording Modes and the Replay Buffer](Recording-Modes-and-the-Replay-Buffer)
- [Games](Games)
