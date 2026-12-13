Title: Autobump System
Slug: docs/reference/autobump
Summary: Create customizable station identification bumps with multiple visual styles, background music, and programming information.

Create customizable station identification bumps with multiple visual styles, background music, and programming information.

## Example

Add an `autobump` block to a station's configuration, and FieldStation42 generates station ID bumps for that station's breaks:

```json
"autobump": {
  "title": "NBC TV",
  "subtitle": "Classic Television",
  "variation": "retro",
  "detail1": "Line 1 of details",
  "detail2": "Line 2 of details",
  "detail3": "Line 3 of details",
  "bg_music": "logo1.mp3",
  "strategy": "both"
}
```

With `"strategy": "both"`, each break opens with a station ID bump and closes with a "Coming up" bump showing what's next. Use `"start"` or `"end"` to autobump only one side of the break and use regular bumps on the other. Every field is described under [Parameters](#parameters).

## Quick Start

```
http://localhost:4242/static/bump/bump.html?title=MTV&subtitle=Music%20Television&variation=retro
```

The bump page is served from the FieldStation42 server at `static/bump/bump.html`. The remaining examples use the relative path `static/bump/bump.html`; prefix it with your server address (for example `http://localhost:4242/`) to open one directly in a browser.

## Parameters

| Parameter | Description | Examples |
|-----------|-------------|----------|
| `title` | **Required.** Station name | `"MTV"`, `"CNN"`, `"ESPN"` |
| `subtitle` | Station tagline | `"Music Television"`, `"Breaking News"` |
| `detail1`, `detail2`, `detail3` | Custom info lines | `"Channel 4"`, `"Broadcasting 24/7"` |
| `variation` | Visual style | `"modern"`, `"retro"`, `"corporate"`, `"terminal"` |
| `bg_color` | Background color (hex) | `"#ff0000"`, `"#1a1a2e"` |
| `fg_color` | Text color (hex) | `"#ffffff"`, `"#000000"` |
| `bg` | Background image URL | `"background.jpg"` |
| `css` | Custom CSS file | `"custom.css"` |
| `next_network` | Show upcoming programs | `"nbc"`, `"mtv"`, `"espn"` |
| `duration` | Auto-hide after seconds | `7`, `10`, `0` (never) |
| `bg_music` | Background music file or URL | `"logo2.mp3"`, `"https://..."` |
| `bg_video` | WebM video file or URL as background | `"intro.webm"`, `"https://..."` |
| `bg_video_audio` | Play the video's native audio (default: `true`; auto-muted when `bg_music` is set) | `true`, `false` |
| `bg_video_loop_count` | Number of times the video loops; bump duration is calculated from this (default: `1`) | `1`, `3` |
| `text_position` | Position of the text block | `"left"`, `"right"`, `"center"`, `"top-left"`, `"top-right"`, `"top-center"`, `"bottom-left"`, `"bottom-right"`, `"bottom-center"` |
| `text_delay` | Seconds before text appears (default: `0`) | `2`, `3.5` |
| `text_fade_in` | Seconds for text to fade in (default: `0`) | `0.5`, `1` |
| `text_fade_out` | Seconds for text to fade out (default: `0`) | `0.5`, `1` |
| `text_hide_before_end` | Seconds before end to hide text (default: `0`) | `1`, `2` |
| `strategy` | Autobump position | `start`, `end`, `both` |

## Visual Styles

### Modern (Default)

Clean, futuristic design with blue gradients

```
static/bump/bump.html?title=TECH TV&subtitle=Future Forward&variation=modern
```

### Retro

80s synthwave aesthetic with neon colors

```
static/bump/bump.html?title=MTV&subtitle=Music Television&variation=retro
```

### Corporate

Professional look with light colors

```
static/bump/bump.html?title=CNN&subtitle=Breaking News&variation=corporate
```

### Terminal

Monospace terminal theme with green text

```
static/bump/bump.html?title=HACKER TV&subtitle=System Online&variation=terminal
```

## Background Music

FieldStation42 includes 7 background music tracks: `logo0.mp3` through `logo6.mp3`

```
# Using built-in music
static/bump/bump.html?title=MTV&variation=retro&bg_music=logo2.mp3

# Using custom music
static/bump/bump.html?title=RADIO FM&bg_music=https://example.com/theme.mp3
```

**Features:**

- Auto-loops during display
- 30% volume by default
- Fades out when bump ends
- Supports MP3, WAV, OGG, M4A

**Add your own music:**

1. Copy files to `fs42/fs42_server/static/bump/music/`
2. Use filename in `bg_music` parameter

## Video Background

Use a WebM video file as the bump background instead of a static color or image. Store video files in `fs42/fs42_server/static/bump/video/` and reference by filename, or use a full URL.

```
static/bump/bump.html?title=MTV&variation=retro&bg_video=intro.webm&bg_video_loop_count=2
```

**Audio behavior:**

- By default, the video's native audio plays (`bg_video_audio=true`)
- If `bg_music` is also set, the video audio mutes automatically and the music track plays instead
- Set `bg_video_audio=false` to silence the video regardless

**Duration calculation:**

The bump duration is computed as: video duration x `bg_video_loop_count`. If the video duration cannot be detected, a 7-second fallback is used.

```
# Loop 3 times, then end
static/bump/bump.html?title=ESPN&bg_video=highlight_reel.webm&bg_video_loop_count=3
```

Video backgrounds also work during fill-break autobumps. Text timing controls (see below) are applied per loop so overlays stay synchronized.

**Add your own videos:**

1. Copy WebM files to `fs42/fs42_server/static/bump/video/`
2. Use the filename in the `bg_video` parameter

## Date and Daypart Selection

In an `autobump` or `off_air_autobump` config, `bg_music`, `bg_video` and `css` can name a folder instead of a file. FieldStation42 then picks a file from that folder based on the date and time each bump is scheduled for, so a station can play holiday music in December or switch styles for prime time.

```json
"autobump": {
  "title": "NBC TV",
  "variation": "retro",
  "bg_music": "holiday",
  "css": "holiday",
  "strategy": "both"
}
```

This works in station configs only, not in `bump.html` URL parameters.

### Where Folders Live

| Setting | Looked for in |
|---------|---------------|
| `bg_music` | `fs42/fs42_server/static/bump/music/<name>/`, then `fs42/fs42_server/static/bump/<name>/` |
| `bg_video` | `fs42/fs42_server/static/bump/video/<name>/`, then `fs42/fs42_server/static/bump/<name>/` |
| `css` | `fs42/fs42_server/static/bump/<name>/` |

A folder directly in `static/bump/` can be shared by all three settings. Files are picked by extension: `.mp3`, `.ogg`, `.wav`, `.m4a`, `.flac` and `.aac` for music, `.webm` for video, and `.css` for CSS.

Folders must be inside `static/bump/`. To use media stored somewhere else, symlink it into `static/bump/` and turn on [follow_static_symlinks](/docs/reference/main-config/#following-static-symlinks).

### Naming Files and Subfolders

Inside the folder, a file (by its name without the extension) or a subfolder can be named for:

| Kind | Examples |
|------|----------|
| Exact date | `December 25`, `July 4` |
| Date range | `November 27 - December 3`, `December 26 - January 2` (ranges can cross the new year) |
| Month | `December` (full month names only) |
| Daypart | A name from [day_parts](/docs/reference/main-config/#day-parts) (`morning`, `daytime`, `prime`, `late`, `overnight` by default), or an hour range such as `18-23` or `23-2` |

### How a File Is Picked

1. **Date matches.** An exact date beats a date range, and a date range beats a month. A range longer than the current month ranks below the month. The best match wins:
    - A matching file is used as-is.
    - In a matching subfolder, a daypart file or folder for the current time is used first, otherwise a random file whose name isn't a date or daypart.
2. **Daypart matches.** If no date match supplies a file, a daypart file or subfolder at the top of the folder that matches the current time.
3. **Anything else.** For music and video, a random top-level file whose name isn't a date, month or daypart. For CSS, no stylesheet is added and the bump uses its `variation` styling.

### Example Folder

```
fs42/fs42_server/static/bump/holiday/
├── December 25.mp3                # Christmas Day only
├── December 25.css
├── November 27 - December 3.css
├── December/                      # the rest of December
│   ├── prime.css                  # 18:00-23:00
│   ├── xmastheme1.mp3
│   └── xmastheme2.mp3
├── morning.css                    # mornings, unless a date above has its own CSS
└── theme.mp3                      # every other day
```

With this folder, the station plays `December 25.mp3` with `December 25.css` on Christmas Day, one of the two `xmastheme` tracks for the rest of December, and `theme.mp3` the rest of the year.

Files are picked when the schedule is built, so changes to the folder show up in newly built schedules.

## Text Layout and Timing

These controls apply to both video and non-video autobumps.

### Text Position

Place the text block anywhere on screen using `text_position`:

| Value | Location |
|-------|----------|
| `center` (default) | Horizontally and vertically centered |
| `left` | Left edge, vertically centered |
| `right` | Right edge, vertically centered |
| `top-left` | Top-left corner |
| `top-center` | Top edge, horizontally centered |
| `top-right` | Top-right corner |
| `bottom-left` | Bottom-left corner |
| `bottom-center` | Bottom edge, horizontally centered |
| `bottom-right` | Bottom-right corner |

For video autobumps, position is relative to the rendered video frame, not the full viewport.

```
static/bump/bump.html?title=HBO&subtitle=Premium Entertainment&text_position=bottom-left
```

### Text Timing

Control when text appears and disappears:

```
# Text fades in after 2 seconds, fades out over 1 second, hides 2 seconds before end
static/bump/bump.html?title=NBC&bg_video=nbc_bumper.webm&text_delay=2&text_fade_in=0.5&text_fade_out=1&text_hide_before_end=2
```

For video autobumps, `text_delay` and `text_hide_before_end` reset each loop so timing stays consistent across multiple plays.

## Programming Integration

Show upcoming shows from FieldStation42 schedule:

```
static/bump/bump.html?title=HBO&subtitle=Premium Entertainment&next_network=hbo
```

Displays next 3 upcoming shows as: `"2:30 PM - Show Title"`

## Filling Breaks with Autobumps

By default, commercial breaks are filled with whatever bumps and commercials are in the rotation. The `fill_break` option lets autobumps take over entire breaks instead, showing a "next up" bumper with a countdown timer in the corner.

Set `fill_break` in your autobump configuration:

```json
{
    "title": "FIELDSTATION42",
    "variation": "retro",
    "fill_break": 1.0
}
```

`fill_break` is a probability from `0.0` to `1.0`:

| Value | Behavior |
|-------|----------|
| `1.0` | Every break is filled with autobumps |
| `0.5` | 50% of breaks use autobumps; the rest use regular bumps and commercials |
| `0.0` (default) | Autobumps are placed normally, breaks are not filled |

When a break is filled, FS42 generates an autobump that runs for the full break duration. The bump displays the "next up" program information and a countdown timer in the corner so viewers know when the show resumes.

## Off-Air Fallback

Set `off_air_autobump` at the top level of your station config to provide a fallback autobump for any scheduled hour that has no programming *and* no `off_air_video` or `off_air_image` configured. Without this fallback, a gap like that is a hard error that stops schedule generation.

```json
{
    "off_air_autobump": {
        "title": "NBC TV",
        "subtitle": "We'll be right back",
        "variation": "retro"
    }
}
```

`off_air_autobump` accepts the same fields as `autobump` -- see [JSON Configuration](#json-configuration) above for the full set.

**Note:** This is currently a config-file-only feature. It isn't exposed in the station editor UI yet, so it needs to be added directly to the station's JSON configuration.

### Basic Station ID

```
static/bump/bump.html?title=NBC&subtitle=Must See TV&detail1=Channel 4&detail2=nbctv.com
```

### With Music and Programming

```
static/bump/bump.html?title=MTV&subtitle=Music Television&variation=retro&next_network=mtv&bg_music=logo2.mp3&duration=7
```

### Custom Colors

```
static/bump/bump.html?title=ESPN&subtitle=The Worldwide Leader&bg_color=%23ff0000&fg_color=%23ffffff
```

## JavaScript API

For dynamic control:

```javascript
configureBump({
    title: 'DISCOVERY',
    subtitle: 'Explore Your World',
    variation: 'modern',
    bgMusic: 'logo1.mp3',
    duration: 5
});
```

## JSON Configuration

For autobump system integration:

```json
{
    "title": "FIELDSTATION42",
    "subtitle": "Your Retro Broadcast Experience",
    "variation": "retro",
    "bg_music": "logo2.mp3",
    "duration": 7,
    "next_network": "fieldstation42"
}
```

With video background and text timing:

```json
{
    "title": "HBO",
    "subtitle": "It's Not TV",
    "bg_video": "hbo_bumper.webm",
    "bg_video_loop_count": 2,
    "text_position": "bottom-left",
    "text_delay": 1.5,
    "text_fade_in": 0.5,
    "text_fade_out": 0.5,
    "text_hide_before_end": 1
}
```

## Color Encoding for URLs

Hex colors must be URL-encoded:

- `#ff0000` (red) becomes `%23ff0000`
- `#ffffff` (white) becomes `%23ffffff`

## Advanced Customization

### Custom CSS Override

Create a CSS file and reference it:

```
static/bump/bump.html?title=LOCAL NEWS&css=custom-styles.css
```

**Common customizations:**

```css
/* Change fonts */
.bump-container .main-title {
    font-family: 'Impact', sans-serif !important;
    font-size: 8rem !important;
}

/* Custom colors and effects */
.bump-container {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%) !important;
}

.bump-container .content-area {
    border: 5px solid #ffffff;
    border-radius: 20px;
    backdrop-filter: blur(10px);
}
```

### Available CSS Selectors

- `.bump-container` - Main container
- `.main-title` - Station name
- `.subtitle` - Tagline
- `.detail-line` - Info lines
- `.variation-retro`, `.variation-modern`, etc. - Style-specific

## Troubleshooting

**No programming data showing?**

- Verify network name exists in FieldStation42
- Check FieldStation42 server is running

**Music not playing?**

- Check file exists in `music/` folder
- Verify file format (MP3, WAV, OGG, M4A)
- Browser autoplay policies may require user interaction

**Colors not working?**

- URL-encode hex values: `#ff0000` -> `%23ff0000`
- Use `!important` in custom CSS if needed

## File Structure

```
fs42/fs42_server/static/bump/
├── music/    # Background music files (MP3, WAV, OGG, M4A)
└── video/    # Background video files (WebM)
```
