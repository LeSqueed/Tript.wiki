# The Player and Making Clips

Click any card in the Library to open it in the player.

![The player, annotated](images/player-annotated.png)

1. **Back** returns to where you came from. `Esc` does the same.
2. **Create highlights** (sessions only): cut highlights from this recording's bookmarks. See [Reviewing Highlights](Reviewing-Highlights).
3. **Review highlights (N)**: go through the highlights Tript made from this session.
4. **Previous / next item** in the playlist (`Shift+Left` / `Shift+Right`), then play, favourite, move to trash, speed, volume and fullscreen.
5. **Overview bar**: the whole recording, with a coloured tick for every bookmark. Click anywhere to jump there.
6. **Zoomed timeline**: a close-up around where you are. Scroll the mouse wheel to zoom, drag to pan, and click to jump. `Shift+click` moves the view to that point.
7. **Clip tools**: add a bookmark, and mark clips (see below).
8. **Side panel**: the [playlist](Playlists) and the list of [bookmarks](Bookmarks).

The pencil next to the title renames the video. The folder button shows the file in Explorer (on Linux, it opens the file's folder in your file manager).

## Making a clip

A clip is a piece of a recording saved as its own video. You can mark several pieces at once and save them as one video or as separate videos.

### Mark the pieces

There are two ways to mark a piece:

- **Quick clip (`M`)** marks 10 seconds centred on where you are. It's the fastest way to grab a moment.
- **Set start (`I`)**, then move to where it should end and press **Set end (`O`)**. Changed your mind after setting a start? Press `Esc` or **Clear start**.

Each piece shows as a box on the zoomed timeline:

![Two pieces marked on the timeline](images/player-regions.png)

- Drag a box to move it, or drag its edges to make it longer or shorter.
- Click a box to select it. Playback then loops that piece while you're inside it, so you can fine-tune the edges.
- If a new piece overlaps an existing one, the existing one is trimmed to make room.

### Create

At the bottom, choose **Create as**:

- **One merged clip** joins all the pieces into one video, in timeline order.
- **Separate clips** saves each piece as its own video, numbered *Title - 01*, *Title - 02* and so on.

Tript remembers your choice for next time. Then press **Create clips**.

For more control, **Adjust details** opens a dialog where you can:

- name the output,
- type exact start and end times, or snap them to where you are with the **Start ←** and **End ←** buttons (they show the current time),
- remove pieces,
- change the volume or mute each audio track (see [Audio Tracks](Audio-Tracks)).

![The Create clip dialog](images/clip-dialog.png)

### While it saves

Clips are made in the background, so you can keep watching. The top bar shows *Creating clips…* while it works. When a clip is ready, a message appears with a **View** button to open it:

![Clip created](images/clip-created-toast.png)

New clips appear in the Library under **Clips**, and in the session's playlist.

## HDR recordings

If you record in HDR, clips keep the HDR picture. HDR video can look washed out on some phones, sites and players. To make SDR versions for sharing, turn on **Convert HDR clips to SDR** in **Settings > General**. New clips from HDR footage are then converted, and HDR clips and highlights get a **Create SDR version** button in the player. The HDR original is always kept.

> **On Linux.** A game captured through obs-vkcapture is recorded in 10-bit HDR. A screen recording of a desktop in HDR mode is labelled HDR once it stops, but is 8-bit, so smooth gradients may band. See [Linux](Linux#hdr).

## Related

- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Bookmarks](Bookmarks)
- [Reviewing Highlights](Reviewing-Highlights)
