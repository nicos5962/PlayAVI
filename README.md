# PlayAVI

Lyrion Music Server (LMS) plugin: **AVI**. Plays the audio track of AVI video files.

## Features

- File types: `avi`
- Discogs release id (NFO `<albumextid>`, Discogs `uniqueid`, tag such as `DISCOGS_RELEASE_ID`, or `[rNNN]` in the folder name) is used as the album id `discogs:<id>`, the same form as the cue sheets, so different releases of the same album / artist are not merged into one album and the videos of a release join its CD tracks
- Scanner-safe registration (`Register.pm`): the tag handler is registered both in the server and in the scanner (`Importer.pm`), without any web / UI dependency
- Tags from an NFO next to the file (priority); otherwise tags (title, artist, album, ...) and audio properties are read with `ffprobe`; the audio stream is decoded by `ffmpeg`
- Transcoding through `ffmpeg` (and `lame` for MP3 output) via `custom-convert.conf`; FLAC is preferred over PCM

## Requirements

- Lyrion Music Server 7.7 or newer (developed on 9.1.1)
- `ffmpeg`, `ffprobe`, `lame` (MP3 output) available to the server

## Installation

Copy the `PlayAVI` folder into the `Plugins` directory of the server cache (for example `/config/cache/Plugins`), then restart Lyrion and rescan the library.

## Files

| File | Purpose |
| --- | --- |
| `install.xml` | Plugin manifest |
| `Plugin.pm` | Server plugin, registers the handler |
| `Importer.pm` | Scanner entry point |
| `Register.pm` | Registers the tag handler (shared by server and scanner) |
| `Formats/` | Tag handler for the file type |
| `custom-types.conf` | File suffix / MIME type |
| `custom-convert.conf` | Transcoding rules |
| `strings.txt` | Text strings |

## Version

27.0.1

## Author

nicos

## Changelog

### 27.0.1
- Short description: "Add support for Audio Video Interleave (AVI) files".
- Artwork of a video with no image in its folder: `cover.jpg` (or `.jpeg`, `.png`) of the parent folder, for example the CD rip of an enhanced CD whose clips sit in a sub-folder; a frame of the video is still the fallback. Never looks above a media folder of the library.

### 27.0.0
- Version numbering by year.
- The album id is written `discogs:<id>` (as the `ALBUM_EXTID` of the cue sheets) whatever its source: NFO, tag of the file, `[rNNN]` in the folder name. A bare Discogs id used to give an album of its own next to the CD album of the same release.
- NFO: `<albumextid>` is the album id, `<comment>` the comment (else the `<tag>`s joined as before), `<totaldiscs>` the number of discs, `<songwriter>` the composer.
- No more "Use of uninitialized value in numeric eq" warning in the scanner log for files whose audio stream has no tags (the warning was harmless).
- NFO with a MusicBrainz album id: the Discogs album id of the NFO is kept (the CD cue sheets now group by it); the album id is only dropped when the NFO has no Discogs id of its own.

### 1.2.0
- A Kodi NFO in the folder of the file (`<file name>.nfo`, else `movie.nfo`) takes priority over the tags of the file and over the tags guessed from the folder and file name: title, artist, album, track, year (`originalyear`, else `year`, else `premiered`), genres, label (`studio`), comment (`tag`s), Discogs id (album id) and MusicBrainz album id (which replaces the Discogs album id, so the file joins the CD album of the release), plus `<disc>` as disc number. Without an NFO the previous mapping applies unchanged.

### 1.1
- Rip folders with a concert date, `(1995-10-15) Place`, are recognised like `(2003) Album`: the artist comes from the folder above, the year from the date, and the date goes into the comment.
- A title that is only the name of an audio stream (`Stereo`, `Surround 5.1`, `Dolby Digital 5.1`, ...) is no longer used as the track title; the title then comes from the file name.

### 1.0
- First release.
