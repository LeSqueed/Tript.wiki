# Bookmarks

A bookmark marks a moment inside a session. It isn't a video, just a point in time you can jump to. Tript uses bookmarks to decide what to cut into [highlights](Reviewing-Highlights).

## Where bookmarks come from

- **Automatically**: for a supported game, Tript detects events on screen as you play (kills, assists, deaths and so on) and bookmarks each one.
- **The bookmark hotkey** (`Ctrl+F10` by default) while you're recording, for moments Tript didn't catch.
- **`B` in the player**, or **Add bookmark**, to mark a spot while you're watching a session back.

## Colours

| Colour | Type | Becomes a highlight? |
|---|---|---|
| Red | Kill | Yes |
| Green | Assist | Yes |
| Blue | Goal | Yes |
| Amber | Death | No |
| Purple | Manual | Only if you made it with the hotkey while recording |

Bookmarks you add later in the player, with `B`, are just markers for yourself. They don't create highlights.

## The Bookmarks panel

In the player, open the **Bookmarks** tab in the side panel.

![The bookmarks panel](images/bookmarks-panel.png)

- The checkboxes at the top show how many of each type there are. Untick a type to hide it from both the list and the timeline, which helps on a long session with hundreds of events.
- Click a row to jump to that moment.
- The most recent bookmark before where you are is highlighted, so you can see where you are in a busy match.
- Manual bookmarks have a bin icon to remove them. Automatic bookmarks can't be removed or moved.

## Related

- [Reviewing Highlights](Reviewing-Highlights)
- [The Player and Making Clips](The-Player-and-Making-Clips)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
