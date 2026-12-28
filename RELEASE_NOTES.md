# MPVKit for Vera

[streamyfin/MPVKit 1.1.1-av1](https://github.com/streamyfin/MPVKit/releases/tag/1.1.1-av1) (mpv 0.42.0, FFmpeg 9.1) for
[Vera](https://github.com/Oldales/vera)'s iPhone and iPad app, with a few additions. LGPL version 3 or later, like the
original: no GPL or nonfree part. `LICENSE`, `THIRD_PARTY.md` and `licenses/` are in the zip. The source is this
release's tag.

## On top of 1.1.1-av1

- FFmpeg's `acompressor`, `alimiter` and `lowshelf` audio filters.
- `--avfoundation-measure-bars=yes` (off by default): the video output measures the black bars that are part of the
  picture, 2.5 times a second at most, and sets `user-data/avfoundation/bars` to
  `<top> <bottom> <left> <right> <width> <height>`, in pixels.
- streamyfin's open pull requests:
  [#4](https://github.com/streamyfin/MPVKit/pull/4) both subtitles show with two on (demrom),
  [#5](https://github.com/streamyfin/MPVKit/pull/5) anamorphic video has its right shape (morganp),
  [#12](https://github.com/streamyfin/MPVKit/pull/12) frames are stamped with the time mpv schedules them for (samuelncui),
  [#16](https://github.com/streamyfin/MPVKit/pull/16) 5.1 and 7.1 on routes that name no channel layout (KhanMechAI).

## For apps

With #12, leave the display layer's control timebase running at rate 1 and never write it. Map picture in picture's
time range onto it instead: it starts at the timebase's time minus mpv's position.

## Thanks

To mpvkit, to Streamyfin and everyone who works on its fork, and to Alex Kim for the AVFoundation video output.
