# Manual installation

Requires **Python 3.9+**, `venv`, and access to the chosen panel connection. MQTT integrations also need an external broker.

## Install from PyPI

Use a virtual environment rather than installing into the system Python:

```bash
python3 -m venv ~/.venvs/pai
~/.venvs/pai/bin/python -m pip install --upgrade pip
~/.venvs/pai/bin/python -m pip install 'paradox-alarm-interface[YAML]==3.8.1'
```

| Optional extra | Needed for |
|---|---|
| `YAML` | YAML config files and the capture-decryption CLI |
| `Pushbullet` | Pushbullet integration |
| `Signal` | PyGObject and pydbus; also requires OS libraries and a separate signal-cli service |

Combine extras if needed, e.g. `'paradox-alarm-interface[YAML,Pushbullet]==3.8.1'`. Do not ignore installation errors for dependencies your selected features require.

## Or install the released source

```bash
git clone --branch 3.8.1 --depth 1 https://github.com/ParadoxAlarmInterface/pai.git
cd pai
python3 -m venv .venv
.venv/bin/python -m pip install '.[YAML]'
```

The repository's default branch is development; select a release tag explicitly. The installed entry point is `pai-service` in the chosen virtual environment.

## Configure and run

```bash
mkdir -p ~/.local/etc
curl -fL https://raw.githubusercontent.com/ParadoxAlarmInterface/pai/3.8.1/config/pai.conf.example \
  -o ~/.local/etc/pai.conf
chmod 600 ~/.local/etc/pai.conf
```

Edit the file in Python syntax, then:

```bash
~/.venvs/pai/bin/pai-service -c ~/.local/etc/pai.conf
```

For a source installation, use `.venv/bin/pai-service` instead. See [Configuration](./Configuration) for YAML/JSON files and environment-override limitations.

## Serial permissions

The service account needs read/write access to the adapter. On Linux, check its owner/group:

```bash
ls -l /dev/ttyUSB0
```

Add the service user to the device's group (often `dialout`, but distribution-dependent), then restart the login/session or service. Prefer a stable `/dev/serial/by-id/...` path.

PAI 3.8.1 does **not** automatically change device permissions. Do not use `chmod 666` or run the whole service as root just to bypass access errors.

## Autostart with systemd

The wiki includes a [service template](https://raw.githubusercontent.com/wiki/ParadoxAlarmInterface/pai/systemd/pai.service).

1. Install it as `/etc/systemd/system/pai.service`.
2. Set `User`, `Group`, and `ExecStart` to the account and absolute virtualenv path you actually use.
3. Put the config at `/etc/pai/pai.conf`, readable by that account but not other users.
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
~/.venvs/pai/bin/python -m pip install --upgrade 'paradox-alarm-interface[YAML]==3.8.1'
```

Replace the tag/version with the desired release; retain any extras you use. For a source install, check out the chosen release and reinstall with `.venv/bin/python -m pip install '.[YAML]'`.

Restart PAI and check logs. Do not use an unqualified `git pull` as a substitute for selecting a release.
