# CyDJ

Discord voice music for Cynthia, with YouTube search, queues, and saved pins.

## Getting started

Use Python 3.11 and compatible Cynthia 2.x. Install FFmpeg and Opus
(`ffmpeg libopus0` on Debian/Ubuntu; `ffmpeg opus` on Arch).
Merge into `plugins.toml` and restart through Cynthia's non-root environment:

```toml
plugins = ["serenagrace/cydj"]
```

Allow `music` in the relevant `allowed_commands` permissions and grant the bot
Connect/Speak in the voice channel. Use `/music play` or `/music search`;
the same group handles playback, queues, and pins.

## FAQ

**What survives restart?** Queues do not. Pins use `music_pins.json` on the drive.
Queues hold 100 tracks; playlists are limited to 50 playable entries.

**Why does the bot leave?** No human listeners, or 30 minutes of idle playback.
Live streams are not queued.

**Restricted YouTube content?** Set `YTDL_COOKIES_FILE` to a private
Netscape-format cookie file in Cynthia's working directory, never Git or the drive.

[Music guide](https://serenegrace.io/docs/cynthia/plugins/cydj/).
Licensed under GPL-3.0-or-later.
