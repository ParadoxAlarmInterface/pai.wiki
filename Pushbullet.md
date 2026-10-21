# Pushbullet

Send filtered notifications and accept text commands through Pushbullet.

For a manual install, include the `Pushbullet` extra (installs `pushbullet.py` and `ws4py`).

## Configuration

```yaml
PUSHBULLET_ENABLE: true
PUSHBULLET_KEY: 'your-access-token'
PUSHBULLET_DEVICE: pai
PUSHBULLET_CONTACTS:
  - 'you@example.com'
PUSHBULLET_MIN_EVENT_LEVEL: INFO
```

Use normalized Pushbullet contact email addresses. PAI sends to its own device and configured contacts. Self-originated pushes can also issue commands; protect the Pushbullet account/token, not just the contact list.

## Commands

Send a message body such as `partition Outside arm` or `partition Outside disarm`. Use the actual sanitized partition key; `all` selects all partitions.

See [text commands](./Text-interfaces#commands) and [event filtering](./Event-filtering). Keep access tokens private.
