Title: Command Line Guide
Slug: docs/reference/command-line
Summary: Full reference for station_42.py - managing catalogs, building schedules, sequences, chapter markers, and more.

The `station_42.py` script is your all-in-one tool for managing catalogs, channels, and schedules. Run it with no arguments for a simple text-based UI, or use the command line for full power and automation.

---

## (Re)Building Catalogs

To build or rebuild catalogs from your station configurations:

```sh
python3 station_42.py --rebuild_catalog
```

To rebuild specific stations (by network name):

```sh
python3 station_42.py --rebuild_catalog WarpTV MovieTV ClassiclTV
```

> **Note:** Rebuilding a catalog deletes its schedules - you'll need to add time to the schedule after rebuilding.

### Other Helpful Catalog Arguments

- `-p` or `--printcat` - Print the catalog for the specified station
- `-c` or `--check_catalogs` - Run basic checks on the specified stations

---

## Building Schedules

There are three options for adding time to schedules:

| Short | Long | Description |
|-------|------|-------------|
| `-d` | `--add_day` | Adds a day to schedule(s) |
| `-w` | `--add_week` | Adds a week to schedule(s) |
| `-m` | `--add_month` | Adds a month to schedule(s) |

Update all schedules:

```sh
python3 station_42.py --add_day
```

Update specific stations:

```sh
python3 station_42.py --add_week WarpTV
```

---

## Deleting Schedules

Delete all schedules:

```sh
python3 station_42.py --delete_schedules
```

Delete schedules for specific stations:

```sh
python3 station_42.py --delete_schedules WarpTV MovieTV ClassiclTV
```

---

## Scan Sequences

When you add new sequences, scan for them:

```sh
python3 station_42.py --scan_sequences
```

Or scan specific stations:

```sh
python3 station_42.py --scan_sequences WarpTV Indie42
```

---

## Rebuilding Sequences

Restart all sequences:

```sh
python3 station_42.py --rebuild_sequences
```

Or rebuild for specific stations:

```sh
python3 station_42.py --rebuild_sequences WarpTV
```

---

## Chapter Markers for Commercial Breaks

FieldStation42 can use **chapter markers** embedded in your video files to decide where commercials go. When a file has chapter markers, breaks land at chapter boundaries (usually scene transitions) instead of being spaced evenly through the show.

Tip: Content archived from DVD often already has chapter markers. To add or edit them yourself, try [chapter-marker-thingy](https://github.com/shane-mason/chapter-marker-thingy).

### Scanning for Chapter Markers

Chapter markers are scanned automatically when you rebuild a catalog:

```bash
python3 station_42.py --rebuild_catalog
```

Each file is scanned once and the result is cached. If you later add or change the chapter markers in a file, the next catalog rebuild notices the file has changed and scans it again.

To rebuild without scanning for chapters:

```bash
python3 station_42.py --rebuild_catalog --skip_chapter_scan
```

To scan a single folder without rebuilding (the files must already be in a catalog):

```bash
python3 station_42.py --chapter_detect_dir catalog/my_shows
```

### How Chapter Markers Work

- Chapter markers are read with ffprobe and cached in the FieldStation42 database (`runtime/fs42_fluid.db` by default)
- Files shorter than 5 minutes are not scanned
- Chapters are only used when `break_strategy` is `"standard"`; `"end"` and `"center"` ignore them
- The number of breaks comes from `break_duration`; if a file has more chapters than needed, breaks are spread across the available chapters
- Files without chapter markers use the station's normal `break_strategy`

### Clearing Cached Chapter Markers

You shouldn't normally need this, since changed files are re-scanned automatically. To force a fresh scan of every file, run these as two separate commands:

```bash
python3 station_42.py --reset_chapters
python3 station_42.py --rebuild_catalog
```

`--reset_chapters` exits after clearing the cache, so any other options given with it are ignored.

### Legacy Black-Frame Break Detection

Older versions could scan for black frames with `-b`/`--break_detect_dir` to guess where breaks should go. This is deprecated, and `-b` now only prints a notice. Break points from earlier scans are still used for files that have no chapter markers, and are discarded automatically if the file changes. To clear them all:

```bash
python3 station_42.py --reset_breaks
```

---

## Other Helpful Scheduling Arguments

- `-u` or `--print_schedule` - Print the schedule for the specified station for the current day
- `-s` or `--schedule` - Print a summary of schedule extents for each station
