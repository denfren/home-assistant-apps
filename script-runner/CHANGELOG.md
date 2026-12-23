# Changelog

## 1.2.0

- Add `notify_service` option (default `persistent_notification.create`) to send notifications to other Home Assistant services, such as mobile app notification services
- Non-persistent services receive `{title, message}` without a `notification_id`; empty stdout sends nothing because those notifications cannot be dismissed
- Add optional `notify_data` JSON object option, merged as the `data` field for non-persistent services (ignored for `persistent_notification.create`)
- Validate `notify_service` against `<domain>.<service>` and `notify_data` as a JSON object, logging an error and skipping or ignoring invalid values safely
- Keep the existing notification when a script fails or times out with empty stdout instead of dismissing it; log a warning and send nothing, while non-empty stdout is still sent even on a non-zero exit

## 1.1.0

- Use a fixed persistent notification ID (`script_runner`) so runs update one notification
- Empty stdout now dismisses the notification
- Git-commit-style stdout: first line is the title, optional blank line, then the message body

## 1.0.0

- Initial release
- One-shot execution on add-on start with stdout sent as a persistent notification
