# Docker

Use [Docker Hub images](https://hub.docker.com/r/paradoxalarminterface/pai) with an external MQTT broker.

| Image | Purpose |
|---|---|
| `paradoxalarminterface/pai:3.8.1` | Reproducible released version; recommended |
| `paradoxalarminterface/pai:latest` | Latest release; moves when a release is published |
| `paradoxalarminterface/pai:dev` | Moving development-branch build; not a stable release |

3.8.x images support **amd64, ARMv7, and ARM64**. ARMv6 and 32-bit x86 are no longer published. Raspberry Pi 1 and the original Zero/Zero W cannot use the ARMv7 image.

The stock image does not include Signal's D-Bus/PyGObject dependencies. Use a [manual installation](./Manual) for Signal.

## Prepare configuration

```bash
mkdir -p ~/docker/pai/config ~/docker/pai/log
curl -fL https://raw.githubusercontent.com/ParadoxAlarmInterface/pai/3.8.1/config/pai.conf.example \
  -o ~/docker/pai/config/pai.conf
chmod 600 ~/docker/pai/config/pai.conf
```

Edit `pai.conf` using **Python syntax**; see [Configuration](./Configuration). Use the broker's reachable hostname/IP, not `localhost` unless it actually runs in the same network namespace.

## Plain

For an IP connection:

```bash
docker run -d \
  --name pai \
  --restart unless-stopped \
  --user "$(id -u):$(id -g)" \
  -v "$HOME/docker/pai/config:/etc/pai:ro" \
  -v "$HOME/docker/pai/log:/var/log/pai" \
  -e TZ=Europe/Tallinn \
  paradoxalarminterface/pai:3.8.1
```

For a serial or PRT3 connection, additionally pass `--device=/dev/ttyUSB0` and `--group-add=<device-group-id>` (replace the placeholder with `stat -c '%g' /dev/ttyUSB0` on Linux). Match `SERIAL_PORT` or `PRT3_SERIAL_PORT` to the container device path. Grant the process access to a GSM modem too if used.

```bash
docker logs --tail 100 -f pai
docker stop pai
```

To update a plain container: pull the chosen tag, stop and remove **only the PAI container**, then recreate it with the same volumes, device mappings, and settings. Pulling alone does not update an existing container. Keep the config/log directories.

<a id="composer"></a>
## Compose

Create `~/docker/pai/compose.yaml`:

```yaml
services:
  pai:
    container_name: pai
    image: paradoxalarminterface/pai:3.8.1
    restart: unless-stopped
    user: "1000:1000"
    environment:
      TZ: Europe/Tallinn
    volumes:
      - ./config:/etc/pai:ro
      - ./log:/var/log/pai
```

Replace `1000:1000` with your `id -u` and `id -g`. Ensure that user can read the config and write the log directory.

For serial/PRT3, add these entries **inside the `pai` service**, replacing `20` with the device's actual host group ID:

```yaml
    devices:
      - /dev/ttyUSB0:/dev/ttyUSB0
    group_add:
      - "20"
```

No published ports are needed for outgoing panel/MQTT connections. Only expose port `10000` if deliberately enabling the [IP interface](./IP-Interface); bind it to a trusted host address and firewall it.

```bash
cd ~/docker/pai
docker compose up -d
docker compose logs --tail 100 -f pai
docker compose stop pai
```

### Updating

Back up the config, edit `image` to the desired release tag, then:

```bash
cd ~/docker/pai
docker compose pull pai
docker compose up -d pai
```

### MQTT does not connect

`localhost` inside the container is the container itself. Use the broker service name when both containers share a Docker network, or a reachable host/LAN address. Check credentials, broker ACLs, and TLS paths in [MQTT](./MQTT-Interface).
