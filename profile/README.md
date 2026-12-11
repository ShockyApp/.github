<p align="center">
  <img src="https://raw.githubusercontent.com/ShockyApp/ShockyHub/main/server/static/logo.svg" width="72" alt="Shocky logo">
</p>

<h1 align="center">Shocky</h1>

<p align="center">
  Open-source control for 433 MHz shock collars, through a cheap ESP32.<br>
  Run your own server, add your shockers, and hand out share links with limits you set.
</p>

<p align="center">
  <a href="https://shocky.app"><b>shocky.app</b></a> ·
  <a href="https://wiki.shocky.app"><b>Getting started</b></a> ·
  <a href="https://wiki.shocky.app/API"><b>API</b></a>
</p>

## Projects

| | |
|---|---|
| [**ShockyHub**](https://github.com/ShockyApp/ShockyHub) | The server: accounts, devices, shockers, share links and the API. One Docker container. |
| [**ShockyFirmware**](https://github.com/ShockyApp/ShockyFirmware) | ESP32 firmware. Flash it from your browser, no tools needed. |
| [**ShockyOSC**](https://github.com/ShockyApp/ShockyOSC) | Links your shockers to VRChat: touches on your avatar set them off. |
| [**ShockyWiki**](https://github.com/ShockyApp/ShockyWiki) | Source for [wiki.shocky.app](https://wiki.shocky.app). |

## How it fits together

```
browser / API ──> ShockyHub ──wss──> ESP32 (ShockyFirmware) ──433 MHz──> shockers
                                      ↑
            ShockyOSC (VRChat) ──UDP──┘  on the same network
```

Safety first: every shocker stops when the ESP32 loses the server, and nothing runs longer than 30 seconds.
