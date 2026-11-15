# Manual installation

Use **Python 3.11+** for a new installation, `venv`, and access to the chosen panel connection. Check the package's Python requirement when updating (the current stable accepts Python 3.9+, while development requires 3.11+). MQTT integrations also need an external broker.

## Install from PyPI

Use a virtual environment rather than installing into the system Python:

```bash
python3 -m venv ~/.venvs/pai
~/.venvs/pai/bin/python -m pip install --upgrade pip
~/.venvs/pai/bin/python -m pip install --upgrade 'paradox-alarm-interface[YAML]'
```

| Optional extra | Needed for |
|---|---|
| `YAML` | YAML config files and the capture-decryption CLI |
| `Pushbullet` | Pushbullet integration |
| `Signal` | PyGObject and pydbus; also requires OS libraries and a separate signal-cli service |

Combine extras if needed, e.g. `'paradox-alarm-interface[YAML,Pushbullet]'`. Without a version pin or `--pre`, pip selects the latest stable compatible with your Python. Do not ignore installation errors for dependencies your selected features require.

## Or install the released source

For source installation, select the tag shown in the [latest release](https://github.com/ParadoxAlarmInterface/pai/releases/latest). Replace `RELEASE_TAG` below with that tag (not the literal placeholder):

```bash
git clone --branch RELEASE_TAG --depth 1 https://github.com/ParadoxAlarmInterface/pai.git
cd pai
python3 -m venv .venv
.venv/bin/python -m pip install '.[YAML]'
```

The repository's default branch is development; select a release tag explicitly. The installed entry point is `pai-service` in the chosen virtual environment.

### Development only

Only use this alternative for [unreleased panel features](./Installation#development-only). It requires Python 3.11+ and installs the moving `dev` branch, not the latest stable release:

```bash
git clone --branch dev --depth 1 https://github.com/ParadoxAlarmInterface/pai.git pai-dev
cd pai-dev
python3 -m venv .venv
.venv/bin/python -m pip install '.[YAML]'
```

Use `.venv/bin/pai-service` from `pai-dev`, rather than the PyPI virtualenv. Configure YAML as below, adding only your panel's development settings. Do not run both instances against the same panel. Retain a config backup before switching between stable and development.

## Configure and run

```bash
mkdir -p ~/.local/etc
touch ~/.local/etc/pai.yaml
chmod 600 ~/.local/etc/pai.yaml
```

Edit `pai.yaml`: copy **one [connection example](./Connection-methods)** (or [PRT3](./PRT3#minimal-configuration)) and add the [MQTT settings](./Configuration#minimal-mqtt-configuration). Replace the example addresses, device path, baud rate, and credentials with yours. The installation above includes the `YAML` extra. Then:

```bash
~/.venvs/pai/bin/pai-service -c ~/.local/etc/pai.yaml
```

For a source installation, use `.venv/bin/pai-service` instead. See [Configuration](./Configuration) for YAML/JSON files and environment-override limitations.

## Serial permissions

The service account needs read/write access to the adapter. On Linux, check its owner/group:

```bash
ls -l /dev/ttyUSB0
```

Add the service user to the device's group (often `dialout`, but distribution-dependent), then restart the login/session or service. Prefer a stable `/dev/serial/by-id/...` path.

PAI does **not** automatically change device permissions. Do not use `chmod 666` or run the whole service as root just to bypass access errors.

## Autostart with systemd

The wiki includes a [service template](https://raw.githubusercontent.com/wiki/ParadoxAlarmInterface/pai/systemd/pai.service).

1. Install it as `/etc/systemd/system/pai.service`.
2. Set `User`, `Group`, and `ExecStart` to the account and absolute virtualenv path you actually use.
3. Put the config at `/etc/pai/pai.yaml`, readable by that account but not other users, and set `ExecStart` to run `pai-service -c /etc/pai/pai.yaml`. Existing Python configs can keep their `.conf` path instead.
4. If using serial, grant the account the device's group permissions.
5. Only if using Signal, add `Wants=signal.service` and `After=signal.service` under `[Unit]`.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pai.service
journalctl -u pai.service -f
```

The template assumes an installation at `/opt/pai/venv`; adjust it for a home-directory virtualenv.

## Updating

Back up the configuration. For a PyPI installation:

```bash
~/.venvs/pai/bin/python -m pip install --upgrade 'paradox-alarm-interface[YAML]'
```

Read the [latest release notes](https://github.com/ParadoxAlarmInterface/pai/releases/latest) and retain any extras you use. For a source install, check out the latest release tag and reinstall with `.venv/bin/python -m pip install '.[YAML]'`.

Restart PAI and check logs. Do not use an unqualified `git pull` as a substitute for selecting a release.

**Next:** [Configure and run PAI](#configure-and-run), check its logs, then choose an [integration](./Home#integrations-and-interfaces).
