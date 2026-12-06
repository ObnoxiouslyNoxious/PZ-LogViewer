# PZ Log Viewer

[![Game: Project Zomboid](https://images.obnox.dev/GAME_PROJECTZOMBOID)](https://steamcommunity.com/app/108600)
[![Latest Release](https://images.obnox.dev/RELEASE_v1.3.0)](https://github.com/ObnoxiouslyNoxious/PZ-LogViewer/releases/latest)
[![License: MIT](https://images.obnox.dev/LICENSE_MIT)](https://opensource.org/licenses/MIT)
![Python 3.X](https://images.obnox.dev/PYTHON_3.X)

[![View my Steam Workshop Page](https://images.obnox.dev/WORKSHOP_VIEW)](https://steamcommunity.com/id/ObnoxiouslyNoxious/myworkshopfiles)
[![Visit my Website](https://images.obnox.dev/WEBSITE_VISIT)](https://obnox.dev)
[![Join My Discord](https://images.obnox.dev/DISCORD_JOIN)](https://obnox.dev/discord)
[![Support me on KoFi](https://images.obnox.dev/KOFI_SUPPORT)](https://obnox.dev/kofi)

A real-time log viewer for Project Zomboid client/server logs. Displays both client and server logs side-by-side with syntax highlighting for errors, warnings, and stack traces.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/5f708f27-fc99-439b-abdc-a22c3daa8d96" />


## Web Version (No Install)

`docs/index.html` is a static page (with its `fonts/` and `img/` folders beside it) that needs no Python and no server. Preview: https://obnox.dev/PZ-LogViewer

1. Click **Choose Zomboid Logs Folder** and select `Zomboid\Logs` (or your `Zomboid` folder).
2. The newest `*_DebugLog.txt` and `*_DebugLog-server.txt` are found automatically and tailed live.
3. On later visits the page remembers your folder. Click **Reconnect** once per browser session, or tick "Allow on every visit" in the browser prompt to skip it.

**Client File...** and **Server File...** let you point a panel at a specific file instead, such as `Console.txt`. **Forget** clears the remembered location.

- Live updates need a Chromium browser (Chrome, Edge, Brave, Opera). Firefox and Safari get a manual file loader without live updates.
- Files are read locally by your browser. Nothing is uploaded and nothing is modified.
- Only the last 2 MB of each log is loaded on open, and the newest 30,000 lines are kept on screen.
- Only logs on the same machine (or a mounted share) can be read.

## Features

- **Real-time updates**: Auto-refreshes every 0.5 seconds
- **Dual-panel view**: Client log and server log side by side
- **Syntax highlighting**: Warnings in yellow, errors and stack traces in red
- **Line highlighting**: The target icon in the bottom left corner highlights lines containing any of the words you type (separate multiple words with ; or ,) in a text colour of your choice
- **Resizable panels**: Drag the divider to adjust panel widths
- **Auto-scroll**: Automatically scrolls to bottom on new content

## Requirements

- Python 3.x (no external packages required)
- A web browser (Chrome, Edge, Firefox, etc.)
- Project Zomboid dedicated server logs

## Setup

1. **Download**: Clone or download this repository:
   ```
   git clone https://github.com/ObnoxiouslyNoxious/PZ-LogViewer.git
   ```
   Or download the ZIP from GitHub and extract it.

2. **Edit `config.json`** and set `logsDir` to your Zomboid Logs folder:

```json
{
    "version": "1.3.0",
    "logsDir": "SET_FILEPATH_HERE",
    "host": "127.0.0.1",
    "port": 8080
}
```

Common log locations:
- **Windows:** `C:\Users\<YourName>\Zomboid\Logs`
- **Linux:** `~/.zomboid/Logs`

2, **Run `start.bat`** (Windows) or execute:
   ```
   python server.py
   ```

3, **Open your browser** to `http://127.0.0.1:8080`

## Usage

| Button | Action |
|--------|--------|
| **Auto** | Toggle auto-refresh on/off |
| **Refresh** | Manually refresh logs |
| **STOP LOGGING** | Shut down the Python server |

## Configuration

Edit `config.json` to change settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `version` | `1.3.0` | Log Viewer version |
| `logsDir` | `SET_FILEPATH_HERE` | Path to your Zomboid Logs folder |
| `host` | `127.0.0.1` | Server bind address |
| `port` | `8080` | Server port |

## Notes

- The PZ Log Viewer reads the most recent log files matching `*_DebugLog.txt` (client) and `*_DebugLog-server.txt` (server)
- Logs are read from disk on each refresh. No files are modified
- The server runs on `127.0.0.1` (localhost) by default. It is not accessible from other devices on your network or the internet. No data is transferred externally. Everything stays on your machine.
