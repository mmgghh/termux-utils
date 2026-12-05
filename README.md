# Termux Utils: Android automation with the Termux:API CLI

`mgt` puts Android's Termux:API commands behind one Python CLI. Use it to
read battery and sensor data in shell scripts, send Android notifications
from a job, access the clipboard, or work with SMS and media in Termux.

- Read device status, location, and sensors in the terminal.
- Use `--json` with commands that return structured data, such as `battery`.
- Browse subcommands and their options in an interactive terminal menu.
- Schedule SMS locally with Android's job scheduler. Delivery depends on
  when Android runs the job.

## Install on Android

Install [Termux](https://f-droid.org/en/packages/com.termux/) and its
[Termux:API companion app](https://f-droid.org/en/packages/com.termux.api/)
from the same source so their signatures match. The links use F-Droid.
The CLI requires Python 3.10 or later. Grant the relevant Android
permissions when using an API that needs them.

Run in Termux:

```bash
pkg install git python termux-api
git clone https://github.com/mmgghh/termux-utils.git
cd termux-utils
python -m pip install .
mgt --help
```

The Python distribution is named `termux-toolbox` and installs the `mgt`
command.

## Quick start

```bash
mgt battery
mgt --json battery
mgt sensor list
mgt notify "Backup" "Finished"
mgt interactive
```

Use `mgt --json battery | jq .percentage` to print the battery percentage in a
script with `jq` installed. The interactive menu needs a terminal. Run
commands that read or write binary data, such as `keystore sign` and
`keystore verify`, directly.

The [command examples](docs/EXAMPLES.md) cover SMS, calls, clipboard,
notifications, camera and microphone, Android's Storage Access Framework,
jobs, Wi-Fi, USB, and NFC. Feature availability depends on the device and
permissions. The SMS wrapper uses `termux-sms-list` instead of the legacy
`termux-sms-inbox` and omits the legacy short flags `-d` and `-n`.

## Development

From the checkout:

```bash
python -m pip install -e '.[dev]'
python -m pytest
```

The automated tests mock calls to Termux:API. A real device is required to
verify Android permissions, hardware access, and compatibility with the
installed version of `termux-api`.

<details>
<summary>Manual smoke-test checklist</summary>

- [ ] `mgt battery` — prints real battery percentage/status
- [ ] `mgt location --provider gps` — prompts for location permission on first run, then prints coordinates
- [ ] `mgt sensor list` — lists real device sensors
- [ ] `mgt sms list --limit 3` — prompts for SMS permission on first run, then lists real messages
- [ ] `mgt sms list --conversations --conversation-nested --conversation-multiple-messages` — returns nested conversations
- [ ] `mgt sms list --type inbox --limit 1 --no-order-reverse` — filters by type and prints newest first
- [ ] `mgt sms schedule <your-number> "test" --in 1m` then wait a minute and `mgt sms scheduled run-due` — a real SMS actually sends and the entry disappears from `mgt sms scheduled list`
- [ ] `mgt sensor all --limit 1` then `mgt sensor cleanup` — reads every sensor once, then releases them
- [ ] `mgt mic record /sdcard/memo.m4a --duration 0` then `mgt mic info` then `mgt mic stop` — records, reports, and stops
- [ ] `mgt contacts list` — prompts for contacts permission on first run, then lists real contacts
- [ ] `mgt clipboard set "test"` then `mgt clipboard get` — round-trips correctly
- [ ] `mgt notify "Test" "Body"` — a real Android notification appears
- [ ] `mgt torch on` then `mgt torch off` — flashlight actually toggles
- [ ] `mgt wifi info` — prints real WiFi connection details
- [ ] `mgt camera photo /sdcard/test.jpg` — prompts for camera permission on first run, then saves a real photo
- [ ] `mgt fingerprint` — prompts the fingerprint sensor and reports the auth result
- [ ] `mgt wallpaper --file /sdcard/pic.jpg` — home screen wallpaper actually changes
- [ ] `mgt wallpaper --file /sdcard/pic.jpg --lockscreen` — lockscreen wallpaper actually changes (regression check for the -l flag fix)
- [ ] `mgt saf managedir` then `mgt saf dirs` — grants folder access via the system picker, then lists it
- [ ] `mgt saf ls <uri>` then `mgt saf read <uri-of-a-file> > /tmp/out` — round-trips a real file's bytes
- [ ] `mgt download "https://example.com/file.zip"` — a real download starts, visible in the notification shade
- [ ] `mgt share /sdcard/photo.jpg` — the Android share sheet appears with the photo attached
- [ ] `mgt notification list` after `mgt notify "Test" "Body"` — the notification appears in the list; `mgt notification remove <id>` clears it
- [ ] `mgt dialog text --title "Name"` — the input dialog appears and the typed text comes back
- [ ] `mgt dialog radio a b c` — the radio dialog appears and the picked value comes back
- [ ] `mgt job schedule ~/hello.sh --period-ms 900000` then `mgt job list` then `mgt job cancel <id>` — the job is scheduled, listed, and cancelled
- [ ] `mgt keystore generate smoketest --algorithm EC` then `mgt keystore list` then `mgt keystore delete smoketest` — the key round-trips
- [ ] `mgt usb list` — lists attached USB devices (empty list is a valid result)
- [ ] `mgt nfc read` — prompts for a tag on NFC-capable devices
- [ ] `mgt api start` — the Termux:API keep-alive service starts without error
- [ ] `mgt interactive` — arrow keys navigate the menu, prompted values run the underlying command correctly, Ctrl+C backs out a level instead of crashing

</details>

## License

[MIT](LICENSE).
