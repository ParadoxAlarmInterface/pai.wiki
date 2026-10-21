# IP interface / Babyware proxy

This is an **incoming** IP150-style proxy for Babyware. It is not the outgoing IP connection used by PAI to reach an IP150.

Use it temporarily on a trusted network. While a client is connected, PAI pauses normal panel activity; monitoring, events, and automations may be interrupted until the client disconnects.

## Configuration

Python (`pai.conf`):

```python
IP_INTERFACE_ENABLE = True
IP_INTERFACE_BIND_ADDRESS = '127.0.0.1'
IP_INTERFACE_BIND_PORT = 10000
IP_INTERFACE_PASSWORD = 'replace-with-a-strong-password'
```

For a remote Babyware client, bind to a reachable trusted interface and allow only that client through the firewall. **Do not expose this port to the internet.**

## Connect

1. Confirm PAI is already connected to the panel.
2. Enable the interface and restart PAI.
3. Point Babyware's local IP connection at the PAI host, port, and interface password.
4. Disconnect Babyware after use and verify PAI resumes normal status updates.

For Docker, bind the service inside the container to `0.0.0.0` and publish port `10000` only on the intended trusted **host** address. Normal MQTT/outgoing panel connections need no published port.

This proxy is for the native binary panel connection, not a way to configure a panel through [PRT3](./PRT3). Reliability varies with client/panel firmware; direct temporary access may be preferable.
