# Supported Games

A supported game comes with a detection model. Tript downloads it the first time you launch the game, then bookmarks your moments and cuts highlights while you play. Any other game can still be recorded as a [custom game](Games), without automatic bookmarks or highlights.

| Game | Status | Bookmarks | Highlights from |
| --- | --- | --- | --- |
| Overwatch | Beta | Kills, assists, deaths | Kills and assists |
| WARDOGS | Beta | Kills, kill assists, deaths, and plays: vehicle destroyed, revive, victory | Kills and kill assists |

**Beta** means detection works, but it can still miss a moment now and then, or mark one that didn't happen. Reports with a short recording of the problem help the most: [join the Discord](https://discord.gg/G4DR3Meumn).

## Overwatch

- Works in any client language, but an English client gives the best results. Tript reads some on-screen text to skip moments you'd rather not keep, such as spectating after you die, and that text is matched in English.
- Detection is tuned for a 16:9 screen. Other aspect ratios are untested.

## WARDOGS

- Needs Tript 1.2.1 or newer.
- Tript reads the game's on-screen notifications, so it expects an English client.
- Vehicle kills, revives and wins show as **Play** bookmarks with the moment's name, for example "Play · Vehicle destroyed". See [Bookmarks](Bookmarks).

## Missing your game?

Every game in **Settings > Games** without a detection model has a **Request this game** button. See [Requesting support for a game](Games#requesting-support-for-a-game).
