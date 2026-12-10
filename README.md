# phone-mic

Use an Android phone as a real microphone on Linux, exposed to every application
as an ordinary input device named **`Phone-Mic`**.

The phone needs no app: `scrcpy` captures its microphone over adb and the audio is
routed into a PipeWire virtual device. The whole interface is a terminal command.

```
 phone microphone                          Linux PC
┌──────────────────┐                    ┌────────────────────────────────────────┐
│ Android device   │  adb / Wi-Fi       │ scrcpy --audio-source=mic              │
│ (no app needed)  │───────────────────▶│        │                               │
└──────────────────┘                    │        ▼                               │
                                        │ phonemic_sink (Audio/Sink, null)       │
                                        │        │ monitor + remap               │
                                        │        ▼                               │
                                        │ phone_mic (Audio/Source) "Phone-Mic"   │
                                        │        │                               │
                                        │        ▼                               │
                                        │ Discord · OBS · browsers · recorders   │
                                        └────────────────────────────────────────┘
```

## Status

| Part | State |
| --- | --- |
| Virtual device (`Phone-Mic`) in PipeWire | **working**, tested; the sink comes from the configuration, the source from `pactl` |
| Phone bridge over `scrcpy` (`--audio-source=mic`) | **working**, tested, nothing to install on the phone |
| Terminal panel (`phone-mic`) | **working**, tested |
| `phone-mic-bridge` systemd user service | **working**, tested, reconnects by itself |

## Requirements

- Linux with PipeWire (tested on CachyOS / PipeWire 1.6, Hyprland).
- On Arch and derivatives:
  ```
  sudo pacman -S --needed pipewire-audio android-tools scrcpy
  ```
  `scrcpy` must be 3.2 or newer: `--audio-source=mic` appeared in that release.
- `pipewire-pulse` running. The remap source is created with
  `pactl load-module`, not by a native PipeWire module: pipewire 1.6 no longer
  ships `libpipewire-module-remap-source`, so nothing is loaded from
  `context.modules`.
- Android phone, Android 11 or newer, on the same network as the PC.

## Install

```bash
git clone git@github.com:lMordhel/Phone-mic.git
cd Phone-mic
./packaging/install.sh
```

The installer is per-user: no root, nothing written under `/usr` or `/etc`, and it
**never restarts PipeWire** (a restart drops Bluetooth links and screencasts). It
copies the panel, the scripts, the configuration and this documentation into
`${XDG_DATA_HOME:-~/.local/share}/phone-mic`, and generates the `phone-mic` command
and the `phone-mic-bridge` unit from that prefix. Moving or deleting the checkout
afterwards breaks nothing.

Before finishing, it checks the environment and names the command that fixes each
problem it finds: `adb`, `scrcpy` 3.2 or newer (the release that added
`--audio-source=mic`), and `pactl` answering from `pipewire-pulse`. A missing tool
never aborts an otherwise valid install; it says what will not work and why.

```bash
./packaging/install.sh --prefix DIR   # install somewhere else
./packaging/install.sh --version      # the version installed here
./packaging/install.sh --help
```

Check it:

```bash
phone-mic status
```

The packaging regressions are static: no root, no audio server, no phone needed.

```bash
packaging/tests/packaging-static.sh
```

## Phone setup

Done once. Nothing is installed on the phone.

1. **Settings → About phone**, tap *Build number* seven times.
2. **Settings → Developer options → Wireless debugging** → enable.
3. Keep the phone on the same Wi-Fi as the PC, screen unlocked.
4. Pair from the PC.

   The phone's **Wireless debugging** screen shows two values: **"IP address & Port"**
   (what `adb connect` uses) and **"Pair device with pairing code"** (a pairing port
   plus a 6-digit code, used once by `adb pair`).

   ```bash
   adb pair 192.168.100.57:PAIR_PORT     # the pairing port; adb then asks for the 6-digit code
   adb connect 192.168.100.57:PORT       # the "IP address & Port" value, NOT the pairing port
   ```

   `adb pair` prompts for the code, and you type the 6 digits shown on the phone.

   After a successful pair, the daily connect is automated by
   `scripts/connect-phone.sh` (it remembers the last port, then mDNS), so you only
   re-pair when the phone forgets the PC.

   The pairing port is also discoverable:
   ```bash
   avahi-browse -prt _adb-tls-pairing._tcp
   ```

## Daily use

```bash
phone-mic            # panel: i start · d stop · r reconnect · a fix routing · m meter · q quit
phone-mic status     # one snapshot
phone-mic start      # start forwarding
phone-mic stop       # stop forwarding
```

Then select **`Phone-Mic`** as the input device:

- **Discord** → Settings → Voice & Video → Input device.
- **OBS** → the microphone source properties → device.
- **Browsers** → the site's microphone picker; grant permission once.

Discord and OBS ignore the system default and cache the device list at startup: if
`Phone-Mic` is missing from a dropdown, restart that application.

### The bridge service

Forwarding belongs to the `phone-mic-bridge` systemd user service, not to the
terminal you start it from:

```bash
systemctl --user start phone-mic-bridge
systemctl --user stop  phone-mic-bridge
systemctl --user status phone-mic-bridge
journalctl --user -u phone-mic-bridge -f
```

Two consequences that matter:

- **Closing the panel or the terminal does not stop the audio.** Only an explicit
  stop does.
- **Reconnection is automatic.** A dropped adb link, a sleeping phone or a scrcpy
  crash ends the process, and `Restart=always` runs the launcher again, which
  reconnects adb (last known port, then mDNS) before resuming audio.

The service is **not** enabled at login on purpose: while it runs it captures the
phone microphone continuously. Enable it if that is what you want:

```bash
systemctl --user enable phone-mic-bridge
```

## Terminal panel

```
phone-mic            # dashboard
phone-mic status     # one snapshot (same as --once)
phone-mic start      # start forwarding
phone-mic stop       # stop forwarding
phone-mic reconnect  # reconnect adb
```

```
╭────────────────────────────────────────────────────────────────────────────╮
│  ◉ PHONE-MIC                                             PIPEWIRE · ADB    │
│  phone as a microphone                                                     │
├────────────────────────────────────────────────────────────────────────────┤
│  PHONE LINK                          INPUT MONITOR                         │
│  ┌─────────────────────────────────┐ ┌─────────────────────────────────┐   │
│  │ ● CONNECTED                     │ │  ▅▅▅▅▅▅▅▅▅▅▅▆▅▅▅▅▅▅▅▅▅▅▆▅▅▆▅▆   │   │
│  │ device     Redmi Note 13        │ │                                 │   │
│  │ transport  Wi-Fi                │ │ INPUT LEVEL                     │   │
│  │ address    192.168.100.57       │ │ ███████████████░░░ -10.5 dB     │   │
│  │ buffer     50 ms                │ │ RMS -20.7 dB   buffer 50 ms     │   │
│  │ routing ok                      │ │                                 │   │
│  └─────────────────────────────────┘ └─────────────────────────────────┘   │
│                                                                            │
│  VIRTUAL MICROPHONE                                                        │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │ ● Phone-Mic  PipeWire remap source                           ACTIVE  │  │
│  │ service active · pid 87349 · routing ok                              │  │
│  │ GAIN     ━━━━━━━━━━━━━━━━● 100%                                      │  │
│  │ VOLUME   ━━━━━━━━━━━━━━━━● 100%                                      │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                            │
├────────────────────────────────────────────────────────────────────────────┤
│  [C] Connect  [X] Stop  [M] Mute  [A] Reroute  [D] Devices  [Q] Quit       │
│  [Tab] gain/volume  [←→] ±5%   ·   focus gain                              │
╰────────────────────────────────────────────────────────────────────────────╯
```

| Key | Action |
| --- | --- |
| `C` | start the bridge service |
| `X` | stop the bridge service |
| `M` | mute / unmute the virtual microphone |
| `A` | move the bridge stream back to the virtual sink |
| `D` | overlay with the PipeWire input devices |
| `Tab` | switch between GAIN and VOLUME |
| `←` `→` | adjust the focused control by 5 % |
| `T` | theme picker (12 themes, saved to `~/.config/phone-mic/tui.conf`) |
| `R` | reconnect adb |
| `Q` | quit (the bridge keeps running) |

### Themes

`T` opens the picker; the choice is saved and used from then on. A theme is a full
palette (background, border, accent, labels, state colours and the three level
colours), not a single accent colour.

| Family | Themes |
| --- | --- |
| Pastel | `pastel-mint`, `pastel-lavender`, `pastel-peach` |
| Dark | `dark-mono`, `dark-ocean` (default), `dark-forest` |
| Light | `light-paper`, `light-sky`, `light-sand` |
| Warm | `warm-amber`, `warm-ember`, `warm-clay` |

```bash
phone-mic --theme warm-ember     # one run, without changing the saved theme
```

By default the palettes are drawn from the nearest xterm-256 cube colours, so a
theme looks the same on every terminal. `PHONE_MIC_EXACT=1` instead redefines the
terminal's own palette with `curses.init_color`: exact RGB where the terminal
honours it (kitty, foot, alacritty), but identical-looking themes where the
terminal advertises the capability and silently ignores it. That is why the cube
is the default.

The picker previews while you move with `j`/`k`, `Enter` applies and saves it, and
`esc` or `t` closes it and restores the saved theme. `phone-mic status` prints the
active theme on its last line.

What each reading means:

- **GAIN** is the volume of the `phone_mic` source itself: what applications
  receive. **VOLUME** is the volume of the bridge stream feeding the sink, i.e. how
  loud the phone signal arrives. Both are real `pactl` controls, not decorations.
- **INPUT MONITOR** shows a waveform of the last ~2 s (one column per 70 ms) over a
  60 dB scale, plus the current peak and RMS. The meter opens its own 8 kHz capture
  client; it is the only extra cost of the panel (~16 kB/s).
- **buffer** is the scrcpy audio buffering (`AUDIO_BUFFER`, 50 ms default). It is
  shown instead of a measured latency because that number is the one that can
  actually be controlled from this side.
- **routing** reports whether the bridge stream is on `phonemic_sink`. Pressing `A`
  fixes it when it drifted.

The panel owns no audio, so quitting it never cuts the microphone. Below 62x20 it
shows a "terminal too small" note instead of drawing a broken frame.

## After a reboot

| Piece | Survives a reboot |
| --- | --- |
| `phonemic_sink` (the sink) | yes, PipeWire reads `60-phone-mic.conf` |
| `phone_mic` (the source) | no, the bridge service creates it on start |
| adb connection | no, the bridge service reconnects when started |
| `scrcpy` forwarding | no, start it with `phone-mic start` |

With a USB cable instead of Wi-Fi there is nothing to reconnect: `adb` finds the
device by itself.

## Configuration

| Setting | Where | Default |
| --- | --- | --- |
| Virtual sink / source names | `conf/60-phone-mic.conf` | `phonemic_sink` / `phone_mic` |
| Where the sink is declared | `conf/60-phone-mic.conf` | PipeWire `context.objects` |
| Where the source is created | `scripts/load-virtual-mic.sh` | the bridge unit's `ExecStartPre` |
| scrcpy audio buffering | `AUDIO_BUFFER` env var | 50 ms (scrcpy default is 200 ms) |
| scrcpy SDL output buffer | `AUDIO_OUTPUT_BUFFER` env var | 8 ms |
| adb endpoint memory | `~/.local/state/phone-mic/` | learned on the first connection |

Lower `AUDIO_BUFFER` for less delay, raise it when Wi-Fi is busy:

```bash
AUDIO_BUFFER=30 ./scripts/scrcpy-mic.sh
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Phone-Mic` listed but silent | scrcpy recreated its stream on the default sink | press `a` in the panel; the watchdog also fixes it within a second |
| You hear your own voice | the microphone test page plays your recording back | close the test page; the chain has no microphone-to-headphones path |
| Audible delay | scrcpy buffers 200 ms by default | the wrapper already uses 50 ms; lower it or use USB |
| `Phone-Mic` missing from a dropdown | the application cached its device list | restart the application |
| `adb` cannot connect | the phone rebooted and the wireless debugging port changed | `./scripts/connect-phone.sh PORT` with the port from the phone |
| Bluetooth headset drops when audio restarts | a PipeWire restart tears down Bluetooth links | never restart PipeWire to apply configuration; use `scripts/load-virtual-mic.sh` |
| Clicky or choppy audio | buffer too low for the network | raise `AUDIO_BUFFER` |
| Bridge stuck retrying | the phone is unreachable or wireless debugging is off | `phone-mic status`, then check the phone |
| No audio anywhere in the system, `pactl` says `Connection refused` | a fragment in `pipewire.conf.d` asks for a module this system does not ship, and the mandatory load aborted the daemon | remove that entry, then `systemctl --user reset-failed pipewire` and start it again |
| Panel shows `AUDIO SERVER DOWN` and `GAIN —` | the audio server does not answer; the panel names that state instead of printing a reading it could not take | run the command the panel prints (`systemctl --user restart pipewire-pulse`), then `journalctl --user -u pipewire -n 20` |
| `phone_mic` missing after a reboot | the remap source is created at runtime, not by the configuration | `systemctl --user restart phone-mic-bridge` |
| Meter flat for the first seconds | `parec` needs ~2 s to join the PipeWire graph and the panel prints `NO SIGNAL` until the first window arrives | normal; it fills once the capture is running |

## Uninstall

```bash
./packaging/install.sh --uninstall
```

That removes exactly what the installer created: the command, the prefix, the unit
and the PipeWire fragment. It stops `phone-mic-bridge` first, because a unit with
`Restart=always` would otherwise keep restarting against files that no longer
exist.

Two things survive on purpose:

- The live `phonemic_sink` and `phone_mic` nodes stay loaded until PipeWire
  restarts, so nothing has to restart it now. They disappear at the next start.
- `~/.local/state/phone-mic/` holds the remembered adb port and address. It is
  written by `scripts/connect-phone.sh`, not by the installer, so it is reported
  and left alone. Remove it by hand if you do not want it.

## What this is not

- **Not an Android app.** No APK is built, published or required.
- **Not a desktop application.** No icon, window or tray entry: the terminal command
  is the whole interface.
- **No custom audio transport.** There is no UDP protocol and no receiver: the live
  audio path is `scrcpy` into `phonemic_sink`, and `Phone-Mic` is a PipeWire remap
  source over that sink.

Work tracking and evidence live in [`odd/tasks/phone-mic.md`](odd/tasks/phone-mic.md).

## License

MIT. See [LICENSE](LICENSE). You may use, modify and redistribute this project,
including commercially, as long as the copyright notice is kept.

