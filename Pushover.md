# Pushover

Pushover is a **notification-only** interface; it does not accept panel commands.

1. Create an account and register your devices at [Pushover](https://pushover.net/).
2. Create an application/API token.
3. Note your user key or a group key, and test a notification on Pushover's website.
4. Add the settings below to PAI and restart it.

## Configuration

```yaml
PUSHOVER_ENABLE: true
PUSHOVER_KEY: 'application-api-token'
PUSHOVER_BROADCAST_KEYS:
  - user_key: 'user-or-group-key'
    devices: '*'  # All devices; or a comma-separated list of device names
PUSHOVER_MIN_EVENT_LEVEL: INFO
```

Use device names exactly as registered, e.g. `Phone,Tablet`. Keep tokens private.

## Notification priority

PAI maps event levels to Pushover priorities; see [Event filtering](./Event-filtering#levels). `CRITICAL` maps to emergency priority, with a 30-second retry interval and 3-hour expiry.

Filter events with `PUSHOVER_EVENT_FILTERS`. A message published to `paradox/notifications/info` can also be forwarded here when the minimum level permits it.
