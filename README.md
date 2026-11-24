# tavle

A small always-on dashboard: an ESP32 board driving a 3.5" ST7796 TFT (320 x 480,
portrait) over SPI, powered over USB-C. Supported boards: ESP32-C3 and
ESP32-S3-WROOM-1 N16R8 (16 MB flash, 8 MB PSRAM). Widgets are laid out on a 3 x 4 grid
from a JSON layout file.

Status: early. The device joins Wi-Fi, has a setup page, fetches its layout
from a URL, and shows live printer data from Moonraker. The `http-json` and
`mqtt` sources are not there yet.

## Wiring

The pins are not fixed in the firmware: they are part of the hardware config
(see Hardware config), so any free pins work. The reference wiring below is
what the firmware uses when no hardware config is written.

| Display pin | ESP32-C3 GPIO | ESP32-S3 GPIO |
|---|---|---|
| VCC | 3V3 | 3V3 |
| GND | GND | GND |
| SCL | 6 | 12 |
| SDA | 7 | 11 |
| SDA-O | 5 | 13 |
| CS | 10 | 10 |
| DC | 4 | 9 |
| RST | 3 | 14 |
| BL | 1 | 21 |

Button: GPIO 0 to GND on both boards (on the S3 this is the BOOT button).
Press it for the next screen; hold it for two seconds and let go to restart.

The display's IM0, IM1 and IM2 jumpers must be set for four-wire SPI (1, 1, 1).

## First setup

1. Power the device. With no saved Wi-Fi it opens its own network, shown on
   the screen as `tavle-xxxx` with a password and a QR code.
2. Scan the QR code with a phone (or join the network by hand). The setup
   page opens by itself; if it does not, go to `http://192.168.4.1`.
3. Pick your Wi-Fi network, enter its password, and press save. An admin
   password is optional.
4. The device joins your network and shows its address for a few seconds.

If the saved network cannot be reached for a minute, the device opens its
setup network again, so Wi-Fi can be changed without a cable.

A board without a screen prints the setup network's name and password on the
USB serial console at startup (`idf.py monitor`).

## Setup page

On your network the page is at `http://tavle.local/` (or the address shown at
startup). It has the Wi-Fi settings, the device name, the layout URL, how
often to check it, whether to keep other screens running (see Screens), a
layout reload button, a next screen button, a reboot button, and firmware
upload.

The device name sets the address: `printer` makes the page
`http://printer.local/`. Without a name the device is `tavle`. When another
device on the network already has the name, the device takes the first free
one of `-2` to `-9` added (`tavle-2`, `printer-2`) and keeps it from then on.
The name stays through firmware updates, over USB or the setup page; only
`idf.py erase-flash` clears it.

Without an admin password, anyone on your network can open the page, change
settings and upload firmware. With one, the page asks for it. The page uses
plain HTTP, so someone watching traffic on the same network could still read
the password.

## Layout

The layout is a JSON file at any URL the device can reach. Set the URL and
how often to check it on the setup page. Examples:

- A file in Klipper's config folder, served by Moonraker:
  `http://<printer>:7125/server/files/config/tavle.json`
  (add the device to `trusted_clients` in `moonraker.conf`)
- Any web server on your network: `http://<host>/tavle.json`
- A raw file on a Git host:
  `https://raw.githubusercontent.com/<user>/<repo>/main/tavle.json`

The device fetches the layout at startup, every few minutes as set, and when
you press reload layout. A layout that changed is shown and saved on the
device. If the URL cannot be reached, or the file is not a valid layout, the
device keeps showing the last good one, also after a restart; the setup page
shows the reason. Without a URL, or before the first successful fetch, a
built-in sample layout is shown.

### Screens

A layout can have several screens; the button or the next screen button on
the setup page moves to the next one. Each board runs a limited number of
sources at once (see Build and flash). A screen may use at most that many
sources and image widgets; a layout with a screen over the limit is refused
and the setup page shows why. Widgets sharing a source count once.

Setting "keep other screens running":

- off: only the screen on show runs its sources. Switching stops them and
  starts the next screen's; graphs start empty. While the new screen waits for
  its first data (at most 3 seconds) the old one stays up with a small grey
  mark in the top-right corner. Pressing again during the wait moves on to
  the following screen.
- on: screens viewed recently keep running in the background as far as the
  board's limits allow, so switching back to them is instant.
- auto: the layout's `"keep_running": true` or `false` if it has one, else the
  board default (off on the ESP32-C3, on on the ESP32-S3).

```json
{
  "keep_running": false,
  "sources": { ... },
  "screens": [ ... ]
}
```

### Printer data (Moonraker)

A `moonraker` source connects to Moonraker's websocket and subscribes to the
printer objects the widgets name:

```json
"sources": {
  "printer": { "type": "moonraker", "host": "10.1.0.231", "port": 7125 }
}
```

Use the port Moonraker answers on: 7125 by default, or the port of Mainsail or
Fluidd when they proxy it. Add the device to `trusted_clients` in
`moonraker.conf` and restart Moonraker; no API key is used. A device that is
not trusted shows "moonraker: Unauthorized" for the source on the setup page.

A widget's `path` is the Klipper object, a dot, and the field, for example
`extruder.temperature`, `heater_bed.target`, `print_stats.state`,
`print_stats.print_duration`, `virtual_sdcard.progress` or
`heater_fan heatbreak_cooling_fan.speed`. Some values are computed by the
device, the same way Mainsail shows them:

| Path | Value |
|---|---|
| `tavle.progress` | progress through the gcode between the slicer's start and end markers (0 to 1) |
| `tavle.slicer_remaining` | the slicer's estimate for the file minus the time printed |
| `tavle.klipper_remaining` | the mean of the next two, Mainsail's default estimate |
| `tavle.file_remaining` | the time printed scaled by `tavle.progress`; settles as the print goes on |
| `tavle.filament_remaining` | the time printed scaled by filament used out of the file's total |
| `tavle.layer` | current layer and layer count, as `12/67` |
| `tavle.filename` | file name without folder and `.gcode`; a slicer suffix like `_PETG_1h18m` is dropped |
| `tavle.thumbnail` | address of the file's thumbnail, for an `image` widget |
| `tavle.filament_used_g` | grams of filament used so far: the slicer's weight for the print, scaled by length used |
| `tavle.filament_total_g` | grams of filament the slicer planned for the print |

The remaining times and the layer show `--` when nothing is printing. Use
`"format": "duration"` to show seconds as `1h 23m`, or `23:05` under an hour.
A value too wide for its cell is drawn smaller; `12/340` that still does not
fit shows only `12`.

A progress bar can show a line of text under its label, such as the file name:

```json
{ "type": "progress", "col": 0, "row": 0, "colspan": 2, "label": "Progress",
  "source": "printer", "path": "tavle.progress", "text_path": "tavle.filename" }
```

An `image` widget shows a PNG whose `http://` address is the widget's value,
scaled to fit the cell:

```json
{ "type": "image", "col": 2, "row": 0, "source": "printer", "path": "tavle.thumbnail" }
```

Fully transparent borders are cut off, so a slicer thumbnail's object fills
the cell. Add `"crop": false` to the widget to show the whole picture.

PNG pictures must be at most 1024 pixels wide and high, 8 bits per channel,
and not interlaced. Slicer thumbnails are; a thumbnail between 100 and 1024
pixels wide is picked. Decoding needs a free 32 KB block of memory. If there
is none, the picture is tried again after 20 seconds.

When memory is short (on the ESP32-C3, mostly for pictures larger than one
cell), a picture is decoded at a half, a third or a quarter of its size and
drawn scaled up to fill the cell, so it looks softer but still shows. Such a
picture is fetched once more after 20 seconds, in case there is room for more
detail by then.

A graph can draw up to three values of one source:

```json
{ "type": "graph", "col": 0, "row": 1, "colspan": 3, "rowspan": 2,
  "source": "printer", "paths": ["extruder.temperature", "heater_bed.temperature"],
  "labels": ["nozzle", "bed"], "min": 0, "max": 260, "period": 10 }
```

`period` is the seconds between points; the graph keeps 30 points.

Widgets show `--` until their first value, and are dimmed while their source
is offline.

### Moonraker data beyond Klipper

A `moonraker` source also reads Moonraker's own data. Each group below is only
asked for when a widget uses one of its paths. A path continues into the
reply with dots; a number picks a list item, and `count` gives a list's
length.

| path | from | updated |
|---|---|---|
| `moonraker.meta.<field>` | the printing file's metadata, for example `filament_name`, `filament_type`, `nozzle_diameter`, `slicer`, `filament_colors.0` | when the file changes |
| `moonraker.proc.<field>` | host stats, for example `cpu_temp`, `system_cpu_usage.cpu`, `system_memory.used`, `websocket_connections` | every second |
| `moonraker.system.<field>` | host description, for example `cpu_info.model`, `distribution.name` | once per connection |
| `moonraker.history.<field>` | job totals: `total_jobs`, `total_print_time`, `total_filament_used`, `longest_print` | after each job |
| `moonraker.queue.<field>` | job queue: `queue_state`, `queued_jobs.count`, `queued_jobs.0.filename` | when it changes |

```json
{ "type": "value", "col": 0, "row": 0, "label": "Pi", "source": "printer",
  "path": "moonraker.proc.cpu_temp", "unit": "°C", "format": "%.0f" }
```

Any other read-only Moonraker method can be read with
`rpc:<method>:<field>`, for example `rpc:server.info:klippy_state`. Such
methods are called every `poll` seconds (a setting of the source, default 60,
at least 5). Only these methods are allowed, so a layout can never control
the printer: `printer.info`, `server.info`, `machine.system_info`,
`machine.proc_stats`, `server.history.totals`, `server.job_queue.status`,
`machine.update.status`, `machine.device_power.devices`,
`server.sensors.list`, `server.announcements.list`, `server.webcams.list`.
A path with another method shows "not allowed", and the setup page names
the method. Replies over 4 KB are dropped, and the setup page says so.

```json
"printer": { "type": "moonraker", "host": "printer.local", "port": 7125, "poll": 30 }
```

### Clock

The clock gets the time from `pool.ntp.org`. Set the time zone on the setup
page as a POSIX TZ string, for example `AEST-10AEDT,M10.1.0,M4.1.0/3`.

Limits: 16 KB per layout file. HTTPS servers must have a certificate from a
widely used authority; self-signed certificates are refused.

## Firmware update

Over USB with `idf.py flash`, or on the setup page: choose
`build/<variant>/tavle.bin` (for example `build/c3/tavle.bin`)
and press upload firmware. The device checks the file, restarts into it, and
goes back to the previous firmware if the new one fails to start.

## Wi-Fi range

Some small ESP32-C3 boards only work with reduced Wi-Fi transmit power, so
the C3 reference wiring caps it at 8.5 dBm (`"wifi_tx_power_qdbm": 34`). If
the device cannot reach your router, raise it in the hardware config in small
steps (up to 84, 21 dBm), or set 0 for the chip default.

## Hardware config

The firmware is built once per chip variant. How the board is wired, which
display it drives and how, and the Wi-Fi power limit are the hardware config,
kept in its own place in flash. It survives firmware updates, and Wi-Fi,
settings and the device name stay when it changes.

| Variant | Chip | Flash | PSRAM |
|---|---|---|---|
| `c3` | ESP32-C3 | 4 MB | none |
| `s3-n16r8` | ESP32-S3 (for example ESP32-S3-WROOM-1 N16R8) | 16 MB | 8 MB octal |

Displays: ST7796 320 x 480 over four-wire SPI (`st7796`).

### Setup tool

`tools/tavle.py` builds and flashes the firmware and writes the hardware
config. Run it from the repository folder in the ESP-IDF shell (ESP-IDF
v5.4), with the board plugged in over USB:

```sh
python tools/tavle.py
```

It finds the board's port and chip and picks the matching variant. You
choose a board wiring (a preset from `presets/boards`, or custom pins) and a
display (`presets/displays`), with its SPI clock, colour order, invert and
mirror options. Pins the chip needs for flash, PSRAM or USB are refused, as
is a pin used twice. The answers are saved to `tavle-hw.json`.

| Option | |
|---|---|
| `--config tavle-hw.json` | use saved answers, no questions |
| `--config-only` | write only the hardware config, no build or flash |
| `--port /dev/ttyACM0` | serial port, when several boards are plugged in |
| `--variant s3-n16r8` | variant, when the board cannot be detected |
| `--dry-run` | show the commands without running them |

`tavle-hw.json` looks like this; `miso`, `rst`, `bl` and `button` can be
`-1` when not connected:

```json
{
  "variant": "c3",
  "board": "ESP32-C3 reference",
  "pins": { "sck": 6, "mosi": 7, "miso": 5, "cs": 10, "dc": 4, "rst": 3, "bl": 1, "button": 0 },
  "wifi_tx_power_qdbm": 34,
  "display": { "driver": "st7796", "spi_mhz": 40, "bgr": true, "invert": false,
               "mirror_x": true, "mirror_y": false }
}
```

Above 40 MHz, SCK, MOSI and CS must be on the chip's fast SPI pins (C3: 6, 7,
10; S3: 12, 11, 10).

### On the setup page

The hardware section shows the config in use and lets you edit it as JSON.
Saving checks it and restarts the device. Wrong but valid pins only cost the
screen or the button; the setup page stays reachable over Wi-Fi. A saved
config that is damaged or not valid for the chip is ignored: the device uses
the reference wiring and the page says why.

## Build and flash

Requires ESP-IDF v5.4. The setup tool above does all of this. By hand, pick
the variant with `-DVARIANT=` and give each variant its own build directory:

```sh
idf.py -B build/c3 -DVARIANT=c3 build
idf.py -B build/c3 -DVARIANT=c3 -p /dev/ttyACM0 flash monitor

idf.py -B build/s3-n16r8 -DVARIANT=s3-n16r8 build
```

Flashing by hand leaves the hardware config as it is; a board that never had
one uses the reference wiring.

Each variant has limits that fit its memory; the setup page shows them. They
apply per screen, see Screens.

| | ESP32-C3 | ESP32-S3 |
|---|---|---|
| sources running at once | 1 | 4 |
| image widgets | 1 | 4 |
