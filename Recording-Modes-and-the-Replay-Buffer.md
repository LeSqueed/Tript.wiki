# Recording Modes and the Replay Buffer

## The three modes

Pick one in **Settings > Recording > Recording mode**.

| Mode | Full recording of each session | Highlights saved while you play | `Ctrl+F7` Quick clip | `Ctrl+F10` Bookmark |
|---|---|---|---|---|
| **Session** | Yes | No, but you can use **Create highlights** afterwards | No | Yes |
| **Session + replay buffer** | Yes | Yes | Yes | Yes |
| **Replay buffer only** | No | Yes | Yes | No |

- **Session** is the simplest. You get the whole match on disk and cut highlights later.
- **Session + replay buffer** gives you everything, and highlights are ready the moment you stop playing. It uses a little more memory.
- **Replay buffer only** is for people who never watch full recordings back and want to save disk space. Only the highlights are kept. In the Library they're grouped under a *Highlights-only session* card.

In *Replay buffer only* mode the Record button reads **Start buffer**, and the top bar says *Buffering* instead of showing a red recording dot.

## What is the replay buffer?

The replay buffer keeps the last few seconds of gameplay in memory. When something happens, Tript can save a highlight that starts *before* the moment it detected, as though it had been recording all along.

## Highlight settings

**Settings > Highlights**:

![Highlight settings](images/settings-highlights.png)

| Setting | What it means |
|---|---|
| **Buffer length** | How many seconds of recent gameplay are kept. This is the longest a Quick clip, or the run-up to a highlight, can be. Default 30 seconds. |
| **Automatic highlights** | Save a highlight each time Tript detects a kill, assist or goal. Needs one of the replay buffer modes. |
| **Seconds before each highlight** | How much lead-up each highlight includes before the moment itself. Default 5. |
| **Seconds after each highlight** | How much each highlight keeps rolling after the moment. Default 8. This can't be lower than the seconds before; if you lower it past that, Tript raises it to match. |

Events close together (a quick double kill, for example) are merged into one highlight instead of two that overlap.

**Reset to defaults** only resets the buffer length and the buffer memory limit. It doesn't touch the before and after seconds.

The memory limit for the buffer (**Maximum buffer size**) is in **Settings > Recording**, under *Encoder and bitrate*. The default (4 GiB) is fine for most people.

## Per-game settings

Any of this can be different for each game. For example, you could use Replay buffer only for one game and full sessions for another. See [Games](Games#customize-for-this-game).

## Related

- [Reviewing Highlights](Reviewing-Highlights)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Trash and Storage](Trash-and-Storage)
