# Web-controlled robot (Raspberry Pi 3)

A four-wheel robot you drive from a web page. University project, Kocaeli University, 2018. Kept as it was built, not maintained.

## What it does

- Drives four DC motors through an L293D driver, in four directions and at three speeds.
- Reads an LDR sensor and tells you whether it is dark outside.
- Turns a power LED on and off from the page.

## How it works

`index.php` shows the control panel and runs the matching Python script for each button:

| Folder | Contents |
|---|---|
| `PythonScripts/` | Motor scripts, one for each direction and speed |
| `LS/` | Light sensor and LED scripts |
| `DCRobotCarControlOverWifi/` | Button images |

The full write-up, with wiring, is in [REPORT.pdf](REPORT.pdf).

## Security

This is a classroom demo. The page has no login, and it runs scripts with `sudo`. The report also sets `chmod 777` on the web folder. Use it only on a private network, and do not copy that setup to a real server.
