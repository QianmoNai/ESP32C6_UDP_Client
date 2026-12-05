**English** | [简体中文](README.zh-CN.md)

# ESP32-C6 UDP client

ESP-IDF application for the **ESP32-C6**. The firmware joins a Wi-Fi network as a station and then runs as a **UDP echo slave**: it listens for a datagram from one configured peer and sends that payload back to the sender.

The checked-in configuration is **ESP-IDF 5.4.2**, target `esp32c6`, **2 MB** flash, and the single-app partition table. The CMake project name is `test1`. Serial monitor baud in that configuration is **115200**.

GitHub shows this English page by default. The same overview in Chinese is [README.zh-CN.md](README.zh-CN.md).

## What the firmware does

Sources under [`main/`](main/) are the entry point, the Wi-Fi station manager, the Wi-Fi/IP event handler, and the UDP sockets.

- Station mode. The SSID and password come from [`main/wifi_config.h`](main/wifi_config.h). You supply those values; this page does not repeat them.
- Status values `DISCONNECTED`, `CONNECTING`, `CONNECTED`, and `RECONNECTING`, with a reconnect task after a disconnect.
- On the transition to connected, a monitor task starts the UDP task. On the transition to disconnected, it stops that task.
- UDP socket on local port **4000**, with broadcast enabled and 8192-byte send and receive buffers.
- One connectivity probe at UDP start, then an echo loop for a single peer.
- Boot log of chip target, core count, feature flags, silicon revision, flash size, and minimum free heap. The first `app_main` message is the info log `ESP32-C6 WiFi连接演示程序启动` (tag `main`). After association, the log includes the IPv4 address, netmask, gateway, AP name, channel, and RSSI.

## UDP behavior

The running task is `udp_communication_task` in [`main/udp_task.c`](main/udp_task.c). `udp_task_start()` creates that task only.

| Item | In the current source |
| --- | --- |
| Local bind | `0.0.0.0:4000` |
| Remote set at init | `255.255.255.255:4000` (broadcast) |
| Probe | One datagram, payload `CONNECTIVITY_TEST`, 2 second send timeout, sent to that remote when the task starts. A failed probe is logged and the task still continues |
| Echo peer | One IPv4 address compared in `udp_communication_task`. Replace it with your master before flashing |
| Echo | The received bytes are sent back to that peer's source address and source port |
| Other senders | Datagrams whose source address does not match the peer are not echoed |
| Receive buffer | 64 bytes in the task. The receive call passes `sizeof(buffer) - 1`, and `udp_comm_receive()` reads at most one byte less than the length it is given |
| Pace | 10 ms receive timeout, then a 1 ms delay before the next loop |
| Idle send task | `udp_send_task()` in the same file is not started. There is no periodic heartbeat in the running path |

`udp_comm_send()` transmits to the broadcast remote stored at init. The echo path uses `udp_comm_send_to()` and does not use that broadcast remote.

The header comment in [`main/udp_comm.h`](main/udp_comm.h) shows an example unicast address. The task does not use that example. Edit [`main/udp_task.c`](main/udp_task.c) for the ports, the broadcast remote, and the echo peer.

## Hardware

- An ESP32-C6 board with Wi-Fi.
- A USB serial connection for download and the 115200 baud log.
- A Wi-Fi network the board can join.
- A host on that LAN that sends UDP to the board's port 4000, if you want to see the echo.

## Configure

### Wi-Fi

Set your own SSID and password in [`main/wifi_config.h`](main/wifi_config.h). [`main/hello_world_main.c`](main/hello_world_main.c) maps those macros to `WIFI_SSID` and `WIFI_PASSWORD`.

```c
#define YOUR_WIFI_SSID "your_wifi_ssid"
#define YOUR_WIFI_PASSWORD "your_wifi_password"
```

Keep real credentials out of commits, issues, and pasted logs. The connect log prints the SSID.

### UDP peer and ports

In `udp_communication_task` in [`main/udp_task.c`](main/udp_task.c):

- `local_port` and `remote_port` (both 4000 in the current source)
- `remote_ip` (the broadcast address used for the probe and for `udp_comm_send()`)
- the IPv4 string compared before an echo is sent

## Build, flash, and monitor

Install ESP-IDF and follow the guide for your board. This tree's `sdkconfig` records **5.4.2** and **esp32c6**:

- [ESP-IDF 5.4.2 Getting Started Guide for ESP32-C6](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32c6/get-started/index.html)
- [ESP32 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)
- [ESP32-S2 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/get-started/index.html)

From the repository root, with the IDF environment exported:

```bash
idf.py set-target esp32c6
idf.py build flash monitor
```

`idf.py set-target` rewrites `sdkconfig` for the chip you name. The binary name follows the CMake project: `test1`.

To choose the serial port:

```bash
idf.py -p PORT flash monitor
```

The optional dev container in [`.devcontainer/`](.devcontainer/devcontainer.json) is based on the `espressif/idf` image and selects the ESP-IDF extension.

## Repository layout

```text
├── CMakeLists.txt              ESP-IDF project file (project name test1)
├── README.md                   English overview (this file, GitHub default)
├── README.zh-CN.md             Chinese overview
├── RELEASE_V1.0.en.md          V1.0 notes in English
├── RELEASE_V1.0.md             V1.0 notes in Chinese
├── pytest_hello_world.py      Espressif hello_world pytest template
├── sdkconfig                   Checked-in config: esp32c6, 2 MB, 115200
├── sdkconfig.ci                Empty
├── main
│   ├── CMakeLists.txt
│   ├── hello_world_main.c      app_main, chip info, Wi-Fi status monitor
│   ├── wifi_config.h           SSID and password macros (you must set these)
│   ├── wifi_manager.c          Station init, connect, status, reconnect
│   ├── wifi_manager.h
│   ├── event_handler.c         WIFI_EVENT and IP_EVENT handler
│   ├── event_handler.h
│   ├── udp_task.c              UDP task and echo loop
│   ├── udp_task.h
│   ├── udp_comm.c              UDP sockets, probe, send, receive
│   └── udp_comm.h
└── .devcontainer               Optional espressif/idf container
```

## Documentation

| Document | English | 简体中文 |
| --- | --- | --- |
| Project overview | [README.md](README.md) | [README.zh-CN.md](README.zh-CN.md) |
| V1.0 release notes | [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md) | [RELEASE_V1.0.md](RELEASE_V1.0.md) |

V1.0 notes add the module map, reconnect timing, and limits. They are the notes for the Wi-Fi and UDP firmware in this tree.

## Troubleshooting

**Download fails**

- Check the USB serial link. Run `idf.py -p PORT monitor` and reset the board to see whether a log appears.
- If the download baud is too high, lower it in `idf.py menuconfig` and try again.

**Wi-Fi does not stay connected**

- Check the SSID and password macros in [`main/wifi_config.h`](main/wifi_config.h).
- Confirm the access point is in range. A wrong password shows up as a disconnect and a reconnect attempt. The reconnect task waits 1 second after `esp_wifi_disconnect()`, calls `esp_wifi_connect()`, then waits 5 seconds.
- `wifi_manager_init()` erases and reinitializes NVS when the partition has no free pages or the NVS version does not match.

**UDP echo does not arrive**

- Allow UDP port 4000 through any host firewall.
- Put the master's IPv4 address into the peer comparison in [`main/udp_task.c`](main/udp_task.c), and send from that address to the board's port 4000.
- The board answers that peer only. The connectivity probe is a single `CONNECTIVITY_TEST` datagram to `255.255.255.255:4000` and is not the echo.
- `udp_comm_receive()` returns a byte count on success and an `esp_err_t` on failure. Several of those error codes are positive, and the task treats every positive return as a length. Details are in the [V1.0 notes](RELEASE_V1.0.en.md#limits).

**`pytest_hello_world.py`**

The file is the Espressif `hello_world` pytest. It waits for the log line `Hello world!`. `app_main` in this tree does not print that line. The script's supported-target and QEMU cases come from that template.

## Support

- Questions about ESP-IDF itself: the [esp32.com](https://esp32.com/) forum.
- ESP-IDF defects and feature requests: [espressif/esp-idf issues](https://github.com/espressif/esp-idf/issues).
- This repository: [QianmoNai/ESP32C6_UDP_Client issues](https://github.com/QianmoNai/ESP32C6_UDP_Client/issues).

When you share a log, remove the SSID and any other network details.

## License

This repository has no `LICENSE` file. [`main/hello_world_main.c`](main/hello_world_main.c) and [`pytest_hello_world.py`](pytest_hello_world.py) carry Espressif's `SPDX-License-Identifier: CC0-1.0` header from the `hello_world` example. The Wi-Fi and UDP sources do not carry an SPDX header.

---

[简体中文](README.zh-CN.md) · [V1.0 notes](RELEASE_V1.0.en.md) · [V1.0 说明（中文）](RELEASE_V1.0.md)
