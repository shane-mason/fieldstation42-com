Title: Server API
Slug: docs/reference/server-api
Summary: Complete REST API reference for FieldStation42 - build-time administration, live player control, volume, system monitoring, and async task management.

Welcome to the FieldStation42 Server API! This is your one-stop guide to understanding and using the comprehensive REST API that powers your broadcasting station. Whether you're setting up your system or controlling live playback, this API has got you covered.

## Quick Start

First things first - let's get your server running!

### Starting the Server

```bash
python3 station_42.py
```

This starts both the API server and web console. Visit **http://localhost:4242** to access the web interface!

### Default Configuration

Your server runs with these defaults (configurable in `main_config.json`):

```json
{
  "server_host": "0.0.0.0",
  "server_port": 4242
}
```

### API Key

If `api_key` is set in `main_config.json`, the web console asks for it once per browser, and every API call must send it, using one of:

- `?api_key=YOUR_KEY` on the URL
- an `X-API-Key: YOUR_KEY` header
- `Authorization: Bearer YOUR_KEY`

Calls without a valid key get a `401`. The examples on this page leave the key out, so add it if security is on. See [API Security](/docs/reference/api-security/) for setup and examples.

## API Overview

The FieldStation42 API is organized around two main concepts:

- **Build-Time APIs**: System administration, configuration, and content management
- **Play-Time APIs**: Live player control, monitoring, and viewer interaction

All endpoints return JSON responses and follow RESTful conventions.

---

## Build-Time APIs

*For setting up your station, managing content, and system administration*

### Web Console

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Main web console interface |
| `GET` | `/remote` | Remote control interface |

### Station Summary & Overview

#### Get Complete Station Summary

```http
GET /summary/
```

Returns comprehensive overview of all stations including catalog and schedule info.

**Response Example:**

```json
{
  "summary_data": [
    {
      "network_name": "PublicDomain",
      "channel_number": 1,
      "catalog_summary": {
        "entry_count": 42,
        "total_duration": 12345.67
      },
      "schedule_summary": {
        "network_name": "PublicDomain",
        "start": "2025-07-13T00:00:00",
        "end": "2025-07-14T00:00:00"
      }
    }
  ]
}
```

#### List All Stations

```http
GET /summary/stations
```

Get a simple list of all station network names.

**Response:**

```json
{
  "network_names": ["PublicDomain", "PBS", "ClassicMovies"]
}
```

#### List Channels

```http
GET /summary/channels
```

A compact channel list, as used by the guide.

```json
{
  "channels": [
    {
      "network_name": "PublicDomain",
      "network_long_name": "Public Domain Television",
      "channel_number": 3,
      "hidden": false,
      "has_schedule": true
    }
  ]
}
```

### Schedule Management

#### Get Schedule Summaries

```http
GET /summary/schedules
```

Returns schedule summaries for all stations.

```http
GET /summary/schedules/{network_name}
```

Get schedule summary for a specific station.

#### Get Detailed Schedule Blocks

```http
GET /schedules/{network_name}?start=YYYY-MM-DDTHH:MM:SS&end=YYYY-MM-DDTHH:MM:SS
```

Retrieve detailed schedule blocks with optional time filtering. Add `include_meta=true` to attach cached NFO metadata to each single-feature block as a `meta` field. Returns `404` for an unknown station.

**Example:** `GET /schedules/PublicDomain?start=2025-07-13T00:00:00&end=2025-07-14T00:00:00`

**Response:**

```json
{
  "network_name": "PublicDomain",
  "schedule_blocks": [
    {
      "content": [...],
      "start_time": "2025-07-13T00:00:00",
      "end_time": "2025-07-13T00:30:00",
      "title": "quickstop",
      "plan": [...],
      "break_strategy": "standard",
      "break_info": {...}
    }
  ]
}
```

#### Get Listings for All Stations

```http
GET /schedules/all?start=YYYY-MM-DDTHH:MM:SS&end=YYYY-MM-DDTHH:MM:SS
```

A lightweight listing of every station's schedule between `start` and `end`, which are both required. Each listing has only `title`, `start_time` and `end_time`, plus `meta` when `include_meta=true`. Titles prefer NFO metadata over the filename.

```json
{
  "start": "2025-07-13T20:00:00",
  "end": "2025-07-13T22:00:00",
  "schedules": {
    "PublicDomain": [
      {"title": "Night of the Living Dead", "start_time": "2025-07-13T20:00:00", "end_time": "2025-07-13T21:30:00"}
    ]
  }
}
```

#### Search Schedules

```http
GET /schedules/search/{network_name}?query=search_term
GET /schedules/search_all?query=search_term
```

Find schedule blocks matching `query` on one station, or across every station. Without `query`, they return all blocks. `search_all` returns `{"query": ..., "results": [{"network_name": ..., "schedule_blocks": [...]}]}`.

### Catalog Management

#### Get All Catalog Entries

```http
GET /catalogs/{network_name}
```

#### Search Catalog

```http
GET /catalogs/search/{network_name}?query=search_term
GET /catalogs/search_all?query=search_term
```

Search one station's catalog, or every station's. Without `query`, they return all entries. `search_all` returns `{"query": ..., "results": [{"network_name": ..., "catalog_entries": [...]}]}`.

#### Get Catalog Summaries

```http
GET /summary/catalogs
```

Returns entry counts for all station catalogs.

### Station Configuration

These are the endpoints the station editor uses. They read and write the JSON files in `confs/`.

#### List Station Configs

```http
GET /stations
```

Returns `{"count": ..., "stations": [...]}` with the raw contents of every station config. A config the player skipped because it failed validation is still listed, with `_draft: true` and the reason in `_draft_reason`.

#### Get Station Config

```http
GET /stations/{network_name}
```

Returns `{"network_name": ..., "station_config": {...}}` with the raw config file contents, or `404`.

#### Create, Update and Delete

```http
POST /stations
PUT /stations/{network_name}
DELETE /stations/{network_name}
```

`POST` and `PUT` take the config wrapped in `station_conf`, the same shape as a file in `confs/`:

```json
{
  "station_conf": {
    "network_name": "MyChannel",
    "channel_number": 42,
    "network_type": "standard",
    "schedule_increment": 30
  }
}
```

All three return `{"success": true, "message": ..., "network_name": ..., "channel_number": ..., "file_path": ...}` and reload schedules on success. `DELETE` removes the config file.

| Status | Meaning |
|--------|---------|
| `201` | `POST` created the station |
| `400` | Missing `network_name`, or the config failed validation |
| `404` | `PUT`/`DELETE` on a station that doesn't exist |
| `409` | `POST` for a station that already exists, or the channel number or name is already used |

### Themes & Styling

#### Get Available Themes

```http
GET /about/themes
```

Lists all available CSS themes for the web interface.

To keep theme files outside the FieldStation42 directory, symlink them into the static themes directory and enable [`follow_static_symlinks`](/docs/reference/main-config/#following-static-symlinks) in your main config.

### Media Files

Used by the custom guide and the station editor to find and serve local files. `path` is relative to the FieldStation42 folder.

| Endpoint | Description |
|----------|-------------|
| `GET /media/list?path=...&type=audio` | List media files in a folder. `type` is `audio` (default), `video` or `any`. Returns `{"path": ..., "files": [...]}`, where each file is a `/media/file` URL |
| `GET /media/file?path=...` | Serve an audio or video file |
| `GET /media/json?path=...` | Serve a JSON file. `confs/main_config.json` is never served (`403`) |
| `GET /media/folders?path=...` | List the subfolders of a folder, skipping hidden ones. Also accepts absolute paths. Returns `{"path": ..., "folders": [...]}` |
| `GET /media/list_videos` | List the videos in `runtime/guide_videos/` as `/guide_videos/...` URLs |

`list`, `file` and `json` only serve files whose real path is inside the FieldStation42 folder, so a symlink that points outside it is refused with `400`. A missing path returns `404`, and an unsupported file type returns `400`.

### Build Operations

*Asynchronous operations that return task IDs for status tracking*

#### Rebuild Catalog

```http
POST /build/catalog/{network_name}
```

Rebuilds catalog for specified station (use "all" for all stations).

**Returns:** `{"task_id": "uuid-string"}`

**Check Status:**

```http
GET /build/catalog/status/{task_id}
```

#### Reset Schedule

```http
POST /build/schedule/reset/{network_name}
```

Completely rebuilds schedule for specified station.

**Check Status:**

```http
GET /build/schedule/reset/status/{task_id}
```

#### Add Time to Schedule

```http
POST /build/schedule/add_time/{amount}/{network_name}
```

Adds the specified time period (e.g., "1d", "12h", "30m") to a station's schedule. Use "all" for every station.

**Check Status:**

```http
GET /build/schedule/add_time/status/{task_id}
```

### Server Management

*Require `api_key` to be set - `403` otherwise. See [API Security](/docs/reference/api-security/#managing-the-server).*

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/manage/status` | Service, git and docker status (`{"enabled": false}` with no key) |
| `POST` | `/manage/restart` | Restart all active `fs42*` systemd user services (`409` if not running under systemd) |
| `POST` | `/manage/stop` | Stop every `fs42*` service and switch to the standby console (`fs42-standby.service`). Without the standby unit it stops everything, and when not under systemd it stops the player. `409` in standby |
| `POST` | `/manage/start` | From standby, start every enabled `fs42*` service as a boot would. `409` when already running |
| `POST` | `/manage/update/check` | `git fetch`; returns `behind`, `ahead` and the incoming commits |
| `POST` | `/manage/update` | `git pull --ff-only`; `409` with git's output and a `reason` (`local edits`, `diverged`, `no upstream`, `detached`, `network`, `unknown`) if it can't fast-forward |
| `GET` | `/manage/config` | The contents of `main_config.json` as `config`, its JSON schema as `schema`, and `unknown`, a list of `{key, suggestion}` for settings FieldStation42 doesn't recognize. `409` if the file isn't valid JSON |
| `PUT` | `/manage/config` | Replace `main_config.json` with the body's `config` object, then restart. See below |

#### Save the Main Configuration

```bash
curl -X PUT -H "X-API-Key: yourkey" -H "Content-Type: application/json" \
  -d '{"config": {"api_key": "yourkey", "start_channel": 3}}' \
  http://localhost:4242/manage/config
```

The body replaces the whole file, so send every setting you want to keep. A safe pattern is to `GET` the config, change it, and `PUT` it back. Settings FieldStation42 doesn't recognize are kept as sent.

- The config is checked against the schema and the same rules the player applies, such as valid regexes and holiday names. On failure it returns `400` with a message naming the setting, for example `day_parts.prime.end_hour: 24 is greater than the maximum of 23`, and the file is left alone.
- `api_key` must be present and not blank (`400` otherwise). To turn API security off, edit the file by hand.
- The previous file is kept as `confs/main_config.json.bak`.
- Under systemd it restarts the running `fs42*` services and returns `{"status": "restarting", "units": [...]}`. If the key changed, the response also sets a session cookie for the new key, so a browser stays signed in.
- Not under systemd, it saves and returns `{"status": "saved", "restart": false, "reason": "..."}`. Restart FieldStation42 yourself to apply the changes.

---

## Play-Time APIs

*For controlling live playback and monitoring your broadcast*

### Player Control

#### Channel Control

```http
GET /player/channels/{channel}
```

Change channel. Use a number, "up", or "down".

**Examples:**

- `/player/channels/5` - Switch to channel 5
- `/player/channels/up` - Channel up
- `/player/channels/down` - Channel down

#### Show Program Guide

```http
POST /player/channels/guide
```

Display the on-screen program guide.

#### Stop Player

```http
GET /player/commands/stop
POST /player/commands/stop
```

Gracefully stop the player.

### On-Air Messages

Both of these are also on the **On Air** section of the web console's Manage page.

#### Ticker

```http
POST /player/ticker
```

Scroll a message across the bottom of the screen.

| Field | Default | Description |
|-------|---------|-------------|
| `message` | | Text to scroll |
| `header` | `FS42` | Label shown at the left of the ticker |
| `style` | `fieldstation` | One of `fieldstation`, `breaking`, `weather`, `sports`, `financial`, `election`. Unknown styles fall back to `fieldstation` |
| `iterations` | `2` | How many times the message scrolls |

```bash
curl -X POST http://localhost:4242/player/ticker \
  -H 'Content-Type: application/json' \
  -d '{"message": "Storm warning until 9pm", "header": "WEATHER", "style": "weather"}'
```

#### Break-In

```http
POST /player/break-in
```

Interrupt whatever is on with a video - an emergency alert, a breaking news bulletin, a station break, anything - then return to the schedule.

```json
{"file_path": "catalog/alerts/eas.mp4"}
```

A relative `file_path` starts from the FieldStation42 folder; an absolute path is used as given. The video plays once, then the channel rejoins its schedule at the current time, so whatever aired during the break-in is skipped, just like real TV. It works on any channel type, including guide and web channels.

- Changing the channel during a break-in ends it.
- Sending another break-in replaces the one that's playing.

The response includes the resolved path:

```json
{"status": "success", "file_path": "/home/pi/FieldStation42/catalog/alerts/eas.mp4"}
```

| Status | Meaning |
|--------|---------|
| `400` | No `file_path` given |
| `404` | The file doesn't exist |
| `503` | The player isn't running |

```bash
curl -X POST http://localhost:4242/player/break-in \
  -H 'Content-Type: application/json' \
  -d '{"file_path": "catalog/alerts/eas.mp4"}'
```

### Web and PPV Channels

| Endpoint | Description |
|----------|-------------|
| `POST /player/web/key/{key}` | Send `PageUp`, `PageDown`, `NavLeft`, `NavRight` or `Enter` to the web or PPV channel that's playing. See [Remote Control](/docs/guides/remote-control/) |
| `POST /ppv/{channel_number}/key/{key}` | Deprecated - use `/player/web/key/{key}` |
| `GET /ppv/{channel_number}` | List a PPV channel's videos with metadata, plus its categories. Add `?category={name}` to list one category's videos |
| `GET /ppv/image/{channel_number}/{filename}` | Serve a PPV poster image. Add `?category={name}` for a poster inside a category |
| `POST /ppv/{channel_number}/play_file` | Play a PPV video |

See [Pay-Per-View](/docs/reference/ppv/) for the PPV endpoints in detail.

### Volume Control

| Endpoint | Description |
|----------|-------------|
| `GET/POST /player/volume/up` | Increase volume by 2% |
| `GET/POST /player/volume/down` | Decrease volume by 2% |
| `GET/POST /player/volume/mute` | Toggle mute on/off |

The step size is set by `VOLUME_STEP` in `fs42/fs42_server/api/player.py`.

**Response Example:**

```json
{
  "action": "up",
  "method": "pulseaudio",
  "status": "success",
  "message": "Volume increased by 2%",
  "volume": "75%"
}
```

### Subtitle and Audio Tracks

| Endpoint | Description |
|----------|-------------|
| `GET/POST /player/mpv/toggle-subtitles` | Show or hide subtitles |
| `GET/POST /player/mpv/cycle-subtitles` | Step through the available subtitle tracks |
| `GET/POST /player/mpv/cycle-audio` | Step through the available audio tracks |

These act on the item currently playing and do not interrupt playback. They return `{"status": "ok"}` once the command is queued, or `503` if the player is not connected. Both the web remote and the IR remote controller drive these same endpoints.

### Parental Controls

Stations configured with [parental controls](/docs/reference/main-config/#parental-controls) hold playback behind a four-digit PIN. These endpoints feed that prompt.

| Endpoint | Description |
|----------|-------------|
| `POST /player/parental/digit/{digit}` | Enter a single PIN digit |
| `POST /player/parental/clear` | Clear the digits entered so far |

`{digit}` must be a single numeric character. Anything else returns `400`. Both endpoints return `{"handled": true}` once the command is queued, or `503` if the player is not connected.

Send one digit per request. The fourth digit completes the attempt: a correct PIN starts the station, and a wrong one clears the entry so the viewer can try again. Digits sent while no PIN prompt is on screen are ignored.

Use `GET /player/status` to tell whether a prompt is waiting before sending digits - this is how the IR remote controller decides whether a number press is a PIN digit or a channel change.

### System Monitoring

#### Player Status

```http
GET /player/status
```

Get current player status and program information.

The payload always includes `awaiting_pin` and `pin_digits_entered`. `awaiting_pin` is `true` while a station is holding playback behind a [parental controls](/docs/reference/main-config/#parental-controls) PIN prompt, and `pin_digits_entered` counts the digits accepted so far. Poll this to decide whether to route number input to `/player/parental/digit/{digit}` instead of a channel change.

Note that this reports the last status the player wrote. If the player exits uncleanly while a PIN prompt is on screen, `awaiting_pin` can remain `true` until the player runs again.

#### System Information

```http
GET /player/info
```

Comprehensive system information including CPU temperature, memory usage, and load averages.

**Response Example:**

```json
{
  "temperature_c": 49.4,
  "temperature_f": 121,
  "temp_source": "vcgencmd",
  "memory": {
    "total_gb": 8.0,
    "available_gb": 6.2,
    "used_gb": 1.8,
    "used_percent": 22.5
  },
  "cpu": {
    "cores": 4,
    "load_1min": 0.15,
    "load_5min": 0.18,
    "load_15min": 0.22,
    "load_percent": 3.8
  },
  "system": {
    "platform": "Linux",
    "architecture": "aarch64",
    "hostname": "fieldstation42"
  }
}
```

#### Connection Status

```http
GET /player/status/queue_connected
```

Check if the player command queue is connected.

---

## Pro Tips for Developers

### Date Format

Always use ISO format for date/time parameters: `YYYY-MM-DDTHH:MM:SS`

### Asynchronous Operations

Build operations return task IDs. Always check status endpoints to monitor progress:

```javascript
// Start rebuild
const response = await fetch('/build/catalog/PublicDomain', {method: 'POST'});
const {task_id} = await response.json();

// Monitor progress
const checkStatus = async () => {
  const status = await fetch(`/build/catalog/status/${task_id}`);
  const {status: taskStatus, log} = await status.json();

  if (taskStatus === 'done') {
    console.log('Rebuild complete!');
  } else if (taskStatus === 'error') {
    console.error('Rebuild failed:', log);
  } else {
    setTimeout(checkStatus, 1000); // Check again in 1 second
  }
};
```

### Volume Control

The API automatically detects and uses the best available audio system:

1. **PulseAudio** (pactl) - Most Linux desktops
2. **ALSA** (amixer) - Raspberry Pi and embedded systems
3. **WirePlumber** (wpctl) - Modern PipeWire systems

### Error Handling

All endpoints return detailed error messages. Always check the response:

```javascript
const response = await fetch('/schedules/NonExistentStation');
if (!response.ok) {
  const error = await response.json();
  console.error('API Error:', error.detail);
}
```

### Cross-Origin Requests

The server does not send CORS headers, so browsers block calls from pages served by another origin. Serve your page from FieldStation42's own `static` folder, or make the calls from a script or server-side tool instead.

---

## Example Workflows

### Setting Up a New Station

1. **Check current stations:** `GET /summary/stations`
2. **Build catalog:** `POST /build/catalog/MyNewStation`
3. **Monitor progress:** `GET /build/catalog/status/{task_id}`
4. **Build schedule:** `POST /build/schedule/reset/MyNewStation`
5. **Verify setup:** `GET /summary/`

### Monitoring Live Broadcast

1. **Check player status:** `GET /player/status`
2. **Monitor system health:** `GET /player/info`
3. **Control playback:** `GET /player/channels/up`
4. **Adjust volume:** `POST /player/volume/up`

### Searching and Managing Content

1. **Search catalog:** `GET /catalogs/search/PublicDomain?query=comedy`
2. **Get schedule:** `GET /schedules/PublicDomain`
3. **Add more content time:** `POST /build/schedule/add_time/1d/all`

---

## Coming Soon

### Build-Time Enhancements

- **Sequence Builder**: `/build/sequences/{network_name}`
- **Bulk Operations**: Multi-station management tools

### Play-Time Features

- **OSD Control**: `/player/osd/display` - Custom on-screen messages
- **Advanced Commands**: System halt, safe shutdown, restart operations
- **WebSocket Endpoints**: Real-time status updates and live controls

---

- **Web Console**: Visit http://localhost:4242 for the graphical interface
- **Source Code**: Check `fs42_server.py` and the `api/` directory for implementation details
