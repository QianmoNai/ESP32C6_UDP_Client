**English** | [简体中文](RELEASE_V1.0.md)

# ESP32-C6 Wi-Fi UDP demo — V1.0

## Overview

- Version: V1.0
- Date: 14 December 2025
- Configured target: ESP32-C6 (`CONFIG_IDF_TARGET="esp32c6"` in the checked-in [`sdkconfig`](sdkconfig))
- ESP-IDF version recorded in that file: 5.4.2
- CMake project name: `test1`

V1.0 is the Wi-Fi station and UDP echo slave in this repository. It connects with the SSID and password in the project, reconnects after a disconnect, and echoes UDP payloads from one peer. The project overview is [README.md](README.md). The Chinese copy of these notes is [RELEASE_V1.0.md](RELEASE_V1.0.md).

## Behavior in this tree

### Wi-Fi station

[`main/wifi_manager.c`](main/wifi_manager.c) initializes NVS, the default event loop, a default station netif, and the Wi-Fi driver in `WIFI_MODE_STA`. [`main/hello_world_main.c`](main/hello_world_main.c) passes `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` from [`main/wifi_config.h`](main/wifi_config.h) into `wifi_manager_connect()`. The station config receives the SSID and password. The authentication threshold is left at the zero-initialized ESP-IDF default.

Status values are `WIFI_STATUS_DISCONNECTED`, `WIFI_STATUS_CONNECTING`, `WIFI_STATUS_CONNECTED`, and `WIFI_STATUS_RECONNECTING`.

`wifi_manager_connect()` returns `ESP_ERR_INVALID_ARG` when the SSID pointer is NULL. Driver calls in the init and connect path use `ESP_ERROR_CHECK`. Association itself finishes later, in the event handler: `IP_EVENT_STA_GOT_IP` marks the station connected, and `WIFI_EVENT_STA_DISCONNECTED` marks it disconnected.

On disconnect, if an SSID is stored and the attempt counter is below `MAX_RECONNECT_ATTEMPTS` (10000), the status becomes `RECONNECTING` and `wifi_reconnect_task` starts. That task calls `esp_wifi_disconnect()`, waits 1 second, calls `esp_wifi_connect()`, and then waits `WIFI_RECONNECT_INTERVAL_MS` (5000). The counter increments when `esp_wifi_connect()` returns `ESP_OK`. The 10000 cap is checked in the disconnect handler, not inside the reconnect loop. A successful connection stops the reconnect task.

If NVS init returns `ESP_ERR_NVS_NO_FREE_PAGES` or `ESP_ERR_NVS_NEW_VERSION_FOUND`, the manager erases NVS and initializes it again.

### UDP echo slave

[`main/udp_comm.c`](main/udp_comm.c) opens an `AF_INET` / `SOCK_DGRAM` socket, sets `SO_BROADCAST`, sets `SO_RCVBUF` and `SO_SNDBUF` to 8192, and binds `INADDR_ANY` on the configured local port. A remote of `255.255.255.255`, `0.0.0.0`, or the string `BROADCAST` is stored as `INADDR_BROADCAST`. Any other remote string is passed to `inet_addr()`.

The task in [`main/udp_task.c`](main/udp_task.c) uses local port 4000, remote port 4000, and remote `255.255.255.255`. At start it sends one probe datagram, payload `CONNECTIVITY_TEST`, through a temporary socket with a 2 second send timeout. A failed probe is logged and the receive loop still runs.

The receive loop waits up to 10 ms. When the source address matches the IPv4 string in that task, the same bytes are sent to the source address and source port. Other source addresses are not echoed. The loop then delays 1 ms. The receive buffer in the task is 64 bytes.

`udp_comm_send()` sends to the stored remote. The echo uses `udp_comm_send_to()`. `udp_send_task()` is not created by `udp_task_start()`, and its queue is never created. The running firmware does not emit a periodic heartbeat.

The Wi-Fi status task in `hello_world_main.c` polls every 2 seconds. It calls `udp_task_start()` when the observed status becomes connected, and `udp_task_stop()` when the observed status becomes disconnected. `app_main`'s own loop wakes every 10 seconds and logs a warning while the station is down. The log line about Ctrl+C refers to the monitor session on the host.

### What is logged

At boot, `print_chip_info()` prints `CONFIG_IDF_TARGET`, core count, the Wi-Fi / BT / BLE / 802.15.4 feature flags reported by the chip, the silicon revision, the flash size, and `esp_get_minimum_free_heap_size()`.

On connect, the manager logs the station IPv4 address, netmask, gateway, AP SSID, channel, and RSSI. The connect path also logs the SSID from the project configuration. It does not log the password. Remove the SSID before sharing a log.

Many `ESP_LOGI` strings in `app_main` are Chinese. The tag for that file is `main`.

## Modules

| Module | Role |
| --- | --- |
| [`main/hello_world_main.c`](main/hello_world_main.c) | `app_main`, chip info, Wi-Fi status task that starts and stops UDP |
| [`main/wifi_manager.c`](main/wifi_manager.c), [`main/wifi_manager.h`](main/wifi_manager.h) | One station: connect, disconnect, status, reconnect task, connected event-group bit |
| [`main/event_handler.c`](main/event_handler.c), [`main/event_handler.h`](main/event_handler.h) | `WIFI_EVENT` (any id) and `IP_EVENT_STA_GOT_IP` |
| [`main/udp_comm.c`](main/udp_comm.c), [`main/udp_comm.h`](main/udp_comm.h) | Socket setup, `send`, `send_to`, `receive`, connectivity probe, `stop` |
| [`main/udp_task.c`](main/udp_task.c), [`main/udp_task.h`](main/udp_task.h) | Task that binds, probes, and echoes |
| [`main/wifi_config.h`](main/wifi_config.h) | `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` |

FreeRTOS event bits `WIFI_CONNECTED_BIT` and `WIFI_FAIL_BIT` live in the Wi-Fi manager header. `wifi_manager_is_connected()` reads `WIFI_CONNECTED_BIT`. The manager keeps a single station netif and one set of static state for the process.

## How to build

Requirements that this tree actually records:

- ESP-IDF 5.4.2 (the version in the header of [`sdkconfig`](sdkconfig))
- CMake 3.16 or newer ([`CMakeLists.txt`](CMakeLists.txt))
- The RISC-V toolchain shipped with that ESP-IDF release (`riscv32-esp-elf-gcc`), because the checked-in target is ESP32-C6
- Flash size in `sdkconfig`: 2 MB (`CONFIG_ESPTOOLPY_FLASHSIZE="2MB"`)
- Partition table: single app, `partitions_singleapp.csv`
- Console and monitor baud: 115200

```bash
idf.py set-target esp32c6
idf.py build
idf.py -p PORT flash monitor
```

Set the SSID and password in [`main/wifi_config.h`](main/wifi_config.h), and set the echo peer in [`main/udp_task.c`](main/udp_task.c), before flashing. Placeholders and the port table are in [README.md](README.md#configure).

Guides linked from the project overview:

- [ESP-IDF 5.4.2 on ESP32-C6](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32c6/get-started/index.html)
- [ESP32 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)
- [ESP32-S2 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/get-started/index.html)

## Timing constants in the source

These are the delays and sizes written in the C sources and `sdkconfig`. They are not a measured throughput or a measured time-to-associate.

| Constant | Value | Where |
| --- | --- | --- |
| Wi-Fi status poll | 2000 ms | `wifi_status_monitor_task` |
| `app_main` idle delay | 10000 ms | `app_main` |
| Reconnect pause after disconnect | 1000 ms | `wifi_reconnect_task` |
| Reconnect interval | 5000 ms | `WIFI_RECONNECT_INTERVAL_MS` |
| Disconnect-handler attempt cap | 10000 | `MAX_RECONNECT_ATTEMPTS` |
| UDP receive timeout | 10 ms | `udp_communication_task` |
| UDP loop delay | 1 ms | `udp_communication_task` |
| Probe send timeout | 2 s | `udp_comm_check_network_connectivity` |
| Socket send and receive buffers | 8192 bytes each | `udp_comm_init` |
| UDP task stack depth / priority | 2048 / 10 | `udp_task_start` |
| Status-monitor stack depth / priority | 2048 / 5 | `app_main` |
| Reconnect-task stack depth / priority | 4096 / 5 | `wifi_manager_start_reconnect_task` |

Stack depth is the third argument to `xTaskCreate` (units of `StackType_t`, not bytes).

<a id="limits"></a>

## Limits

1. Payloads are cleartext UDP. This tree has no TLS, no application encryption, and no OTA client.
2. The running UDP task echoes one compiled-in IPv4 peer on port 4000. It is a slave for that peer. `udp_task_start()` does not create the extra send task.
3. `udp_comm.h` describes `udp_comm_receive()` as returning `esp_err_t`, with `ESP_OK` for success. The function returns the byte count on success. `ESP_ERR_TIMEOUT` (0x107) and `ESP_ERR_INVALID_STATE` (0x103) are positive. `udp_communication_task` treats every positive return as a length, then writes a NUL at that index in a 64-byte buffer. The `else if` branches for an unexpected port and for a timeout are not taken for those positive codes. An unexpected source port is rejected inside `udp_comm_receive()` only after the datagram has already been removed from the socket.
4. The connectivity probe reports that `sendto` accepted the datagram. It does not wait for a reply.
5. [`pytest_hello_world.py`](pytest_hello_world.py) is the Espressif `hello_world` pytest and expects the log line `Hello world!`. This application's `app_main` does not print it.
6. The checked-in `sdkconfig` selects ESP32-C6 only. `idf.py set-target` can retarget the build; this release note does not claim the result on any other chip.

## Items the V1.0 note listed as later work

The original V1.0 note listed these as future items. They are not implemented in this tree:

- TLS for the session
- OTA updates
- More configuration options
- MQTT
- Power-management changes

## Changelog

### V1.0 (14 December 2025)

- First recorded release of this demo.
- Wi-Fi station connect path and a reconnect task.
- UDP receive path with a broadcast remote, a connectivity probe, and an echo to one peer.
- Boot-time chip information and Wi-Fi status logs.

These notes were revised so the text matches `main/` and `sdkconfig`. Figures that were not in the source (RAM and flash footprint, time to join the AP, a 5 second heartbeat, an Xtensa toolchain string, and a chip list copied from the `hello_world` example) are not repeated here.

---

[Project overview](README.md) · [简体中文](RELEASE_V1.0.md)
