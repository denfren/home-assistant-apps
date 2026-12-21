# Script Runner

Run a user-defined shell script once when the add-on starts and turn its standard output into a Home Assistant persistent notification. The add-on is one-shot: each start runs the script exactly once, then the container stops cleanly. Use a Home Assistant automation to trigger it on a schedule.

## Usage

1. Install the add-on. Start it once if needed so its configuration directory is created.
2. Place your script in the add-on's configuration directory. Inside the container this directory is `/config`, which corresponds to `/addon_configs/<hash>_script_runner/` on the Home Assistant host.
3. Set the `script` option to the script filename (relative to `/config`, for example `run.sh`) or an absolute path under `/config` (for example `/config/run.sh`).
4. Configure the remaining options as needed. Every time the add-on is started, the script runs once and the add-on stops again when it finishes.

The script does not need to be executable; it is run with `bash`.

Example `run.sh`:

```bash
#!/bin/bash
cat <<'EOF'
Backup finished

All 3 snapshots uploaded successfully.
EOF
```

This creates or updates the `script_runner` notification with title `Backup finished` and body `All 3 snapshots uploaded successfully.`. Running a script that produces no stdout removes the notification.

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `script` | string | `run.sh` | Script file under `/config` to run. Path traversal outside `/config` is rejected. |
| `timeout` | integer (seconds) | `60` | Maximum runtime for the single run. A timed-out run is killed and logged. |
| `title` | string | `Script Runner` | Fallback notification title, used when the first stdout line is blank. |

## Running on a schedule

Because the add-on runs once per start and then stops, trigger it from a Home Assistant automation using `hassio.addon_start` with the add-on slug `script_runner`:

```yaml
automation:
  - alias: Run Script Runner every hour
    triggers:
      - trigger: time_pattern
        hours: "/1"
    actions:
      - action: hassio.addon_start
        data:
          addon: script_runner
```

Starting the add-on manually from the Home Assistant interface triggers a single run as well.

## Output and notification contract

- Standard output is captured after the script finishes.
- A single persistent notification with the fixed ID `script_runner` is used. Each run updates that same notification rather than creating a new one.
- If stdout is empty after trimming whitespace, the `script_runner` notification is removed (dismissed) if it exists.
- If stdout is non-empty, it uses a git-commit-style format:
  - The first line is the notification title (leading and trailing whitespace trimmed).
  - The remaining lines are the message body. An optional blank line between title and body is ignored, and leading/trailing whitespace is trimmed from the body.
  - If the first line is blank, the configured `title` option is used and the whole output becomes the body.
  - If there is no body, the notification is created with an empty message.
- The message body is capped at 4000 characters. If longer, only the first 4000 characters are kept and a truncation note is appended.
- Notification errors are logged in the add-on log.
- Start and exit status messages, as well as the script's stderr, are written to the add-on log.

The add-on calls the Home Assistant core API through the Supervisor proxy using `SUPERVISOR_TOKEN`. No additional Home Assistant configuration is required.

## Troubleshooting

### Script not found

Verify the file exists in `/addon_configs/<hash>_script_runner/` on the Home Assistant host and that the `script` option points to that filename relative to `/config`.

### No notification appears

Check the add-on log. The script must write non-whitespace output to stdout; output written to stderr only is logged but does not trigger a notification. Note that a run with empty stdout dismisses the existing `script_runner` notification.

### Script timed out

Increase the `timeout` option, or reduce the work done in one run.
