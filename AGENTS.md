# streamlabels-linux: agent guide

A Python daemon that listens to the Streamlabs socket and writes one text file per stream label for OBS.

## Commands

```sh
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/pytest
bash -n install.sh && bash -n uninstall.sh
```

The tests start a local Socket.IO server in place of Streamlabs, so they need no account.

To try a command without touching a real installation, set `HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, and `XDG_RUNTIME_DIR` to an empty folder first.

## Layout

| Path | Contents |
| --- | --- |
| `streamlabels/streamlabs.py`, `twitch.py` | The two event sources. |
| `streamlabels/events.py` | The event types that both sources produce. |
| `streamlabels/state.py` | Turns events into label values and history. |
| `streamlabels/writer.py` | Writes the label files. |
| `streamlabels/daemon.py`, `cli.py` | The service and the commands. |

## Conventions

- File names and default formats match the official Stream Labels app. A renamed label breaks a scene in OBS.
- Values that Streamlabs sends for a label win over the values that the daemon computes.
- Write a label file atomically, and only when its value changes. OBS reads it once a second.
- The socket token and the Twitch token are secrets. Keep them out of logs, tests, and issues.
- `assets/demo.json` is the storyboard of the README GIF. After a change that the GIF shows, rebuild it with the `repo-standard` skill.
