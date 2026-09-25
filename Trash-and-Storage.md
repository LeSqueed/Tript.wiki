# Trash and Storage

## Deleting

Delete from the bin icon on a card, the bin button in the player, the `Delete` key in the player, or several items at once with **Select** in the Library. Tript asks first:

![The delete dialog](images/delete-dialog.png)

- **Move to trash** is the default. You can get it back later.
- **Delete permanently (skip trash)** removes it for good straight away.
- **Delete linked highlights** (sessions only) also removes the automatic highlights cut from that session. Favourited highlights are always kept, and clips you made yourself are never touched. You can make this ticked by default in **Settings > General**.

The one exception is [reviewing highlights](Reviewing-Highlights), where `Delete` moves a highlight to the trash without asking and shows a **Restore** button instead.

A session that's still recording can't be deleted.

## The trash

Open it from the **Trash** tab in the Library.

![The trash](images/library-trash.png)

- **Restore** puts an item back where it was. If a file with the same name has appeared there since, the restored one is renamed, and Tript tells you.
- **Delete permanently** removes selected items for good. **Empty trash** removes everything.
- Each row shows when it was deleted and when it will be removed for good.

The trash empties itself after **1 day** by default. Change it in **Settings > Storage > Empty the trash after**: 1 day, 7 days, 30 days or Never.

## Where your files are

Everything is under one folder, `Videos\Tript` by default (`~/Videos/Tript` on Linux). You can change it in **Settings > Storage > Recording folder**.

```
Videos\Tript\
  Overwatch\
    sessions\      full recordings
    highlights\    automatic highlights and Quick clip hotkey saves
    clips\         clips you made
  metadata\        bookmarks, titles, favourites (don't edit)
  .trash\          the trash (don't edit)
```

You can copy videos out of these folders to share them. Don't rename or move files inside them while Tript is running, or it loses track of their bookmarks and titles. Use the rename button in the player instead.

## When the drive fills up

**Settings > Storage** shows how much space you have and how much each game uses.

![Storage settings](images/settings-storage.png)

Set **Keep this much free**, then choose what happens when you get close:

- **Pause recording**: Tript stops recording until you free up space.
- **Remove the oldest**: Tript empties the trash first, then deletes your oldest sessions. Favourites are never removed.

**Free up space now** runs the same cleanup straight away.

## Related

- [Sessions, Clips and Highlights](Sessions-Clips-and-Highlights)
- [Reviewing Highlights](Reviewing-Highlights)
