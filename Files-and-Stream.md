[← Back to Home](Home)

# Files & Stream

## GET /files/browse/ — Directory Listing

| Param | Required | Description |
| --- | --- | --- |
| `path` | No | Directory path relative to compilation root |
| `search` | No | Filter items by name (e.g. ".mp3") |

## GET /files/info/ — File Metadata

| Param | Required | Description |
| --- | --- | --- |
| `path` | Yes | File path relative to compilation root |

## GET /files/cover-art/ — Cover Art Image

| Param | Required | Description |
| --- | --- | --- |
| `path` | Yes | Audio file path relative to compilation root |
| `small` | No | "true" — returns a degraded ~128px JPEG instead of the full-size embedded art |

The original is often a 600×600 PNG around 1 MB. `small=true` serves the same image downscaled to a few KB — use it for anything drawn at thumbnail size, and as a fast first paint before the full-size one loads.

```
GET /files/cover-art/?path=Compilation/…/Lucid Dreams.mp3&small=true
```

## GET /files/download/ — Audio Stream

The primary audio streaming endpoint. Supports HTTP Range requests — the browser `<audio>` element handles seeking automatically when you set `src`.

| Param | Required | Description |
| --- | --- | --- |
| `path` | Yes | File path relative to compilation root |
| `small` | No | "true" — for an image path, returns a degraded/downscaled version instead of the original |

`small=true` only makes sense when `path` points at an image (e.g. a cover art file) — pass it to shrink a large cover for a thumbnail without fetching the full-size original. For audio, it has no effect.

```
GET /files/download/?path=Compilation/cover.jpg&small=true
```

Simple playback:

```
<audio
  controls
  src={`https://juicewrldapi.com/juicewrld/files/download/?path=${encodeURIComponent(song.path)}`}
/>
```

Manual Range request (for custom seeking):

```
fetch(
  `https://juicewrldapi.com/juicewrld/files/download/?path=${encodeURIComponent(path)}`,
  { headers: { Range: 'bytes=0-1048575' } }
)
// Returns 206 Partial Content with Content-Range header
```

Responses: `200 OK` full file · `206 Partial Content` range

## ZIP Operations

**POST** `/start-zip-job/`

Start a background ZIP job. Returns a `job_id` for polling.

```json
{ "paths": ["Compilation/song1.mp3", "Compilation/song2.mp3"] }
```

**GET** `/zip-job-status/{job_id}/`

Poll ZIP job progress.

**POST** `/cancel-zip-job/{job_id}/`

Cancel an in-progress ZIP job.

**POST** `/files/zip-selection/`

Immediate ZIP stream (not background).

```json
{ "paths": ["Compilation/Folder"] }
```
