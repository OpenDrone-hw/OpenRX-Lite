# OpenRX Lite

Open-source 2.4 GHz ExpressLRS radio control receiver module with telemetry,
for any radio-controlled build: cars, boats, robots and aircraft. OpenRX Lite
combines an ESP32-C3 and SX1281 with an on-board ceramic link antenna in a
10.0 x 11.5 mm board.
It passes the received channels over serial (CRSF) on its RX and TX pads to a
controller, for example a flight controller or a vehicle or robot controller.

**Not in production.** Incutec does not make this version and orders are
closed. The design stays open source. The receivers in the shop are
[OpenRX Lite-UFL](https://github.com/OpenDrone-hw/OpenRX-Lite-UFL) and
[OpenRX Mono](https://github.com/OpenDrone-hw/OpenRX-Mono).

<p>
<img src="images/front.png" width="400" alt="OpenRX Lite front" />
<img src="images/back.png" width="400" alt="OpenRX Lite back" />
</p>

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenRX-Lite.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)
[![Discord](https://img.shields.io/badge/Discord-%23receivers-5865F2?logo=discord&logoColor=white)](https://discord.com/channels/1494019459822653512/1494758332903456969)
[![Video](https://img.shields.io/badge/YouTube-How%20ExpressLRS%20Receivers%20Work-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ssmQkRkXE84)
[![OSHWA](https://img.shields.io/badge/OSHWA-BE000030-0099b0)](https://certification.oshwa.org/be000030.html)

## Specifications

| | |
|---|---|
| Band | 2.4 GHz |
| Radio | SX1281 |
| Antenna | On-board ceramic |
| Telemetry power | 13 dBm (20 mW) |
| Protocol | CRSF |
| MCU | ESP32-C3 |
| Input | 5 V pad |
| Firmware | ExpressLRS |
| Flashing | Betaflight passthrough or Wi-Fi |
| Dimensions | 10.0 x 11.5 mm |
| PCB | 6-layer, 1.0 mm |

Technical write-up, part list and layout constraints: [AGENTS.md](AGENTS.md).

## In the line

What pairs with what, and what is available:
[opendrone.be](https://opendrone.be).

## Contributing

To load the KiCad-Library, use `git submodule update --init` or `git clone --recurse-submodules https://github.com/OpenDrone-hw/OpenRX-Lite`

Furthermore, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE).
