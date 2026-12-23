Title: Pay-Per-View (PPV)
Slug: docs/reference/ppv
Summary: Video-on-demand interface for FieldStation42 - browse and play movies with metadata, poster art, and TMDB integration.

Video-on-demand interface for FieldStation42. Browse movies with the navigation keys on your remote and press confirm to play. Shows a slideshow with posters, titles, and descriptions.

Metadata handling: checks for local NFO files first, falls back to TMDB API if missing. You can manually curate some content and automate the rest. Optimized for CRT displays.

## Setup

Create a station config file like `confs/ppv_movies.json`:

```json
{
  "station_conf": {
    "network_name": "Movie Library",
    "channel_number": 42,
    "network_type": "web",
    "content_dir": "catalog/ppv",
    "web_url": "http://<IP_ADDRESS_OR_HOST>:4242/static/ppv/ppv.html?channel=42"
  }
}
```

Drop your movie files in `catalog/ppv/`. Supported: `.mp4`, `.avi`, `.mkv`, `.mov`, `.wmv`, `.flv`, `.webm`, `.m4v`

For TMDB matching, put the year in the filename: `The Matrix (1999).mp4`

### Categories (optional)

Subfolders of `content_dir` become categories, one level deep:

```
catalog/ppv/
  The Matrix (1999).mp4
  Gladiator (2000).mp4
  action/
    Batman Begins (2005).mp4
    Collateral (2004).mp4
  comedy/
    Office Space (1999).mp4
    Zoolander (2001).mp4
```

The movies in the top folder come first. Navigating past either end of them lands on a card for each category, showing its name and how many titles it holds. Keep going and you wrap back around to the movies. Press confirm on a category card to browse it.

Inside a category, you page through its movies with a **Back** card where the list wraps around. Press confirm on Back to return to the top level, landing on the category you just left.

- Category cards use the folder name as written, so name your folders the way you want them displayed.
- Folders with no videos in them are skipped, and folders nested deeper than one level are ignored.
- Posters and NFO files sit next to the videos inside each subfolder, the same as at the top level.
- If the top folder has no movies of its own, PPV opens straight onto the category cards.
- With no subfolders, PPV is a single flat list as before.

The slideshow timer only cycles through movies and skips the category and Back cards. The one exception is a top folder with no movies, where it steps through the category cards.

### TMDB Setup (optional)

Get a free API key at https://www.themoviedb.org/signup (Settings -> API -> Request an API Key)

Add it to `confs/main_config.json`:

```json
{
  "tmdb_api_key": "your_api_key_here"
}
```

Without TMDB, you'll need to create NFO files manually.

For testing, you can access at `http://localhost:4242/static/ppv/ppv.html?channel=42`

## Controls

PPV does not read the keyboard directly. Keys reach it through the FieldStation42 server, sent by the [remote controller](/docs/guides/remote-control/#web-channel-navigation) or the nav pad on the [web remote](/docs/reference/web-remote/).

- **Navigation Up / Navigation Down** (`Page Up` / `Page Down` by default) - Navigate movies
- **Confirm** (`Enter` by default) - Play selected movie, open the selected [category](#categories-optional), or go back from a category

The slideshow advances on its own every 10 seconds by default, and navigating restarts the timer.

## Manual Metadata

PPV reads the same [NFO sidecar files](/docs/reference/nfo-metadata/) as the rest of FieldStation42, so Kodi-format XML and plain text both work. Whatever the format, PPV displays three things: a title, an info line, and a description.

Which field lands in which slot depends on the NFO type:

| NFO type | Title | Info line | Description |
|----------|-------|-----------|-------------|
| Movie (`<movie>`), and any other type | `title` | `year` | `plot` |
| Music video (`<musicvideo>`) | `title` | `artist` | `album` |
| Episode (`<episodedetails>`) | `title` | `show_title` | `plot` |
| Plain text | line 1 | line 2 | line 3 |

For a movie library, `<movie>` is the natural fit:

```xml
<?xml version='1.0' encoding='utf-8'?>
<movie>
  <title>The Big City</title>
  <year>1958</year>
  <plot>In this feature, they talk about the big city and what that means.</plot>
</movie>
```

Plain ascii text still works if you want something quicker to type. Put the title, info line, and description on the first three lines.

Example `The_Big_City.nfo`:

```
The Big City
Unknown Artist
In this feature, they talk about the big city and what that means.
```

Unlike the rest of the system, PPV content is not cataloged, so PPV parses NFO files straight from disk each time it builds the listing. Edits show up on the next page load with no catalog build needed.

Poster images: same base filename as video (`movie.mp4` -> `movie.jpg` or `.png`)

## Metadata Priority

1. Local NFO -> use it (skip TMDB)
2. Local image -> use it (skip TMDB)
3. No NFO -> fetch from TMDB
4. No image -> use TMDB poster

Mix and match as needed. TMDB data gets cached in `catalog/.tmdb_cache/`

## URL Parameters

- `channel` (required) - channel number
- `duration` - slideshow duration in ms (default: 10000)
- `variation` - theme: `modern`, `retro`, `terminal`
- `css` - custom CSS file
- `bg` - background image
- `bg_color` - background color
- `music` - path (relative to the project root) to a folder of audio files to use as this channel's background music, e.g. `runtime/ppv_music/my_folder`
- `random_music` - `true` (default) plays the playlist in random order; `false` plays it in the order the files are listed

Example: `?channel=42&duration=15000&variation=retro`

## Background Music

Each PPV channel can have its own playlist by adding `&music=<path>` to its `web_url`, e.g.:

```
/static/ppv/ppv.html?channel=42&music=runtime/ppv_music/my_folder
```

Any audio files (`.mp3`, `.ogg`, `.wav`, `.flac`, `.aac`, `.m4a`, `.opus`) placed in that folder are picked up automatically, and play back in random order by default. Add `&random_music=false` to play them in order instead.

If `music` isn't set, the channel falls back to the shared playlist defined in `fs42/fs42_server/static/ppv/music_playlist.json`:

```json
{
  "music_files": [
    "music/track1.mp3",
    "music/track2.mp3"
  ]
}
```

Loops at 30% volume, stops when you play a video.

## API Endpoints

- `GET /ppv/{channel_number}` - list the top-level videos with metadata, plus a `categories` list of subfolders (`name`, `content_count`)
- `GET /ppv/{channel_number}?category={name}` - list the videos in one category
- `GET /ppv/image/{channel_number}/{filename}` - serve poster images; add `?category={name}` for a poster inside a category
- `POST /ppv/{channel_number}/play_file` - send play command to player queue

Example play request:

```json
{
  "file_path": "catalog/ppv/The_Matrix_(1999).mp4"
}
```

## Troubleshooting

**Movies not showing?** Check file extensions, verify `content_dir` path, check server logs.

**Category missing?** It needs at least one video file directly inside it. Folders nested deeper than one level aren't shown.

**TMDB not working?** Verify API key in `confs/main_config.json`, include year in filenames. Rate limit is 40 req/10s.

**Posters not loading?** Check filename matches video, browser console for errors.
