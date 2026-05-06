# ESP-IDF Setup Guide (macOS)

## Prerequisites

- macOS with Zsh shell
- [eim](https://github.com/espressif/idf-im-cli) — ESP-IDF Installation Manager

## 1. Install the eim CLI

`eim` ships as part of the `eim.app` bundle. Symlink it onto your PATH:

```zsh
sudo ln -s /Applications/eim.app/Contents/MacOS/eim /usr/local/bin/eim
```

Verify:

```zsh
eim --help
```

## 2. Manage ESP-IDF Versions

List installed versions:

```zsh
eim list
```

Select a version:

```zsh
eim select v6.0.1
```

## 3. Activate the Environment

Source the activation script for the selected version:

```zsh
source /Users/leonardhaile/.espressif/tools/activate_idf_v6.0.1.sh
```

Verify:

```zsh
idf.py --version
# ESP-IDF v6.0.1
```

## 4. Make Activation Persistent

Add the source line to `~/.zshrc` so it runs automatically in every new shell:

```zsh
echo '\n# ESP-IDF v6.0.1\nsource /Users/leonardhaile/.espressif/tools/activate_idf_v6.0.1.sh' >> ~/.zshrc
```

## 5. Build a Project

Copy a built-in example and build it:

```zsh
cp -r $IDF_PATH/examples/get-started/hello_world ~/my_project
cd ~/my_project
idf.py set-target esp32
idf.py build
```

## 6. Flash and Monitor

Find your device port:

```zsh
ls /dev/tty.* | grep -i -E "usb|uart|serial"
```

Flash and open the serial monitor:

```zsh
idf.py -p /dev/tty.usbserial-0001 flash monitor
```

Press `Ctrl+]` to exit the monitor.

## Installed Versions

| Version | Path | Status |
|---------|------|--------|
| v6.0.1 | `~/.espressif/v6.0.1/esp-idf` | **selected** |
| v5.5.4 | `~/.espressif/v5.5.4/esp-idf` | installed |
| v5.4.4 | `~/.espressif/v5.4.4/esp-idf` | installed |

## Key Environment Variables (set by activation script)

| Variable | Value |
|----------|-------|
| `IDF_PATH` | `~/.espressif/v6.0.1/esp-idf` |
| `IDF_TOOLS_PATH` | `~/.espressif/tools` |
| `ESP_IDF_VERSION` | `6.0` |
| `IDF_PYTHON_ENV_PATH` | `~/.espressif/tools/python/v6.0.1/venv` |
