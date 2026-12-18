# Raspberry Pi 5 Bee Camera

**Status:** Working · **Category:** Cameras

Outdoor PoE-powered observation camera for the beehive and backyard wildlife, streaming over RTSP/HLS via MediaMTX.

## Hardware
- Raspberry Pi 5 with NVMe + PoE+ HAT
- High-resolution USB camera
- TP-Link 65 W PoE switch
- Weatherproof enclosure (shaded mount)

## Software
- MediaMTX (RTSP/HLS)
- OpenCV

## Features
- Single-cable PoE power + network
- RTSP stream feeds the private camera page

## Next steps
- [ ] Motion-triggered clips
- [ ] Time-lapse of hive activity

## Code
Source runs on: **Pi 5 bee camera**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh bee-camera /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
