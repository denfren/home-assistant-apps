# Script Runner

Run a user-defined shell script once when the add-on starts and turn its standard output into a Home Assistant notification. The add-on is one-shot: each start runs the script exactly once, then the container stops cleanly. Use a Home Assistant automation to trigger it on a schedule.

By default the output is sent as a persistent notification. You can instead point `notify_service` at another Home Assistant notification service, for example a mobile app notify service, to notify devices directly.

## Usage

1. Install the add-on. Start it once if needed so its configuration directory is created.
2. Place your script in the add-on's configuration directory. Inside the container this directory is `/config`, which corresponds to `/addon_configs/<hash>_script_runner/` on the Home Assistant host.
3. Set the `script` option to the script filename (relative to `/config`, for example `run.sh`) or an absolute path under `/config` (for example `/config/run.sh`).
4. Configure the remaining options as needed. Every time the add-on is started, the script runs once and the add-on stops again when it finishes.

The script does not need to be executable; it is run with `bash`.

Example `run.sh`:

```bash
#!/bin/bash
cat <<'SCRIPT'
Backup finished

All 3 snapshots uploaded successfully.
SCRIPT
```

With the default `notify_service` (`persistent_notification.create`), this creates or updates the `script_runner` notification with title `Backup finished` and body `All 3 snapshots uploaded successfully.`. Running a script that succeeds with no stdout removes that notification; a failed run with no stdout keeps the existing notification.

To notify a mobile device instead, set `notify_service` to the device's notify service and optionally provide `notify_data`:

```yaml
notify_service: notify.mobile_app_phone
notify_data: '{"url": "/lovelace/0", "clickAction": "/lovelace/0"}'
```

Mobile push notifications do not render Markdown links as clickable links. Use `notify_data` with the mobile app's `url`/`clickAction` fields if you want tapping the notification to open a page.

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `script` | string | `run.sh` | Script file under `/config` to run. Path traversal outside `/config` is rejected. |
| `timeout` | integer (seconds) | `60` | Maximum runtime for the single run. A timed-out run is killed and logged. |
| `title` | string | `Script Runner` | Fallback notification title, used when the first stdout line is blank. |
| `notify_service` | string | `persistent_notification.create` | Home Assistant service to call, in `<domain>.<service>` form using letters, digits or underscores. An invalid value is logged and the notification is skipped. |
| `notify_data` | string | `""` | Optional JSON object merged as the `data` field for non-persistent services, useful for mobile fields such as `url` or `clickAction`. Ignored for `persistent_notification.create`. Invalid JSON or non-object values are logged and ignored. |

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
- If stdout is non-empty, it uses a git-commit-style format:
  - The first line is the notification title (leading and trailing whitespace trimmed).
  - The remaining lines are the message body. An optional blank line between title and body is ignored, and leading/trailing whitespace is trimmed from the body.
  - If the first line is blank, the configured `title` option is used and the whole output becomes the body.
  - If there is no body, the notification is created with an empty message.
- Non-empty stdout is sent or used to update the notification even if the script exits non-zero or is killed by the timeout. The run's exit status is still logged.
- If stdout is empty after trimming whitespace and the script exited with status 0, the notification is dismissed in persistent mode (or nothing is sent for other services), as described below.
- If stdout is empty after trimming whitespace and the script exited non-zero or timed out, a warning is logged and the existing notification is kept: nothing is dismissed and nothing is sent, for any `notify_service`.
- The message body is capped at 4000 characters. If longer, only the first 4000 characters are kept and a truncation note is appended.
- Notification errors are logged in the add-on log.
- Start and exit status messages, as well as the script's stderr, are written to the add-on log.

### Persistent notification mode

When `notify_service` is `persistent_notification.create` (the default):

- Standard output is sent to `persistent_notification/create` with the fixed `notification_id` `script_runner`, so each run updates the same notification rather than creating a new one.
- If stdout is empty after trimming whitespace and the script succeeded (exit status 0), the `script_runner` notification is removed (dismissed) if it exists.
- If stdout is empty and the script failed or timed out, the existing `script_runner` notification is left untouched and a warning is logged.
- `notify_data` is ignored in this mode.

### Other notification services

For any other valid `notify_service` (for example `notify.mobile_app_phone` or `notify.notify`):

- Standard output is sent to `http://supervisor/core/api/services/<domain>/<service>` as `{title, message}` with no `notification_id`.
- If `notify_data` is set to a valid JSON object, it is included as the `data` field: `{title, message, data: {...}}`. The `title` and `message` fields cannot be overwritten by `notify_data`.
- If stdout is empty after trimming whitespace and the script succeeded (exit status 0), nothing is sent and the add-on logs that non-persistent notification services cannot be dismissed.
- If stdout is empty and the script failed or timed out, nothing is sent and a warning is logged; existing notifications are left untouched.

The add-on calls the Home Assistant core API through the Supervisor proxy using `SUPERVISOR_TOKEN`. No additional Home Assistant configuration is required.

## Troubleshooting

### Script not found

Verify the file exists in `/addon_configs/<hash>_script_runner/` on the Home Assistant host and that the `script` option points to that filename relative to `/config`.

### No notification appears

Check the add-on log. The script must write non-whitespace output to stdout; output written to stderr only is logged but does not trigger a notification. Note that a successful run with empty stdout dismisses the existing `script_runner` notification in persistent notification mode, and sends nothing in other modes; a failed or timed-out run with empty stdout keeps the existing notification and sends nothing. Also verify `notify_service` is a valid `<domain>.<service>` name and that `notify_data`, if set, is a JSON object.

### Script timed out

Increase the `timeout` option, or reduce the work done in one run.
