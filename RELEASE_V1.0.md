[English](RELEASE_V1.0.en.md) | **简体中文**

# ESP32-C6 Wi-Fi UDP 演示程序 V1.0

## 版本概览

- 版本号：V1.0
- 发布日期：2025 年 12 月 14 日
- 已配置目标：ESP32-C6（已提交的 [`sdkconfig`](sdkconfig) 中 `CONFIG_IDF_TARGET="esp32c6"`）
- 该文件记录的 ESP-IDF 版本：5.4.2
- CMake 工程名：`test1`

V1.0 是本仓库中的 Wi-Fi 站点与 UDP 回发从机。它使用工程内配置的 SSID 和密码连接，断开后重连，并把一个对端发来的 UDP 载荷回发回去。项目总览见 [README.zh-CN.md](README.zh-CN.md)。本说明的英文版是 [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md)。

## 当前源码中的行为

### Wi-Fi 站点

[`main/wifi_manager.c`](main/wifi_manager.c) 初始化 NVS、默认事件循环、默认站点 netif，并以 `WIFI_MODE_STA` 启动 Wi-Fi。[`main/hello_world_main.c`](main/hello_world_main.c) 把 [`main/wifi_config.h`](main/wifi_config.h) 中的 `YOUR_WIFI_SSID` 和 `YOUR_WIFI_PASSWORD` 传入 `wifi_manager_connect()`。站点配置里写入 SSID 和密码。认证阈值保持 ESP-IDF 零初始化后的默认值。

状态取值为 `WIFI_STATUS_DISCONNECTED`、`WIFI_STATUS_CONNECTING`、`WIFI_STATUS_CONNECTED`、`WIFI_STATUS_RECONNECTING`。

SSID 指针为 NULL 时，`wifi_manager_connect()` 返回 `ESP_ERR_INVALID_ARG`。初始化和连接路径上的驱动调用使用 `ESP_ERROR_CHECK`。关联结果在事件里完成：`IP_EVENT_STA_GOT_IP` 把站点标为已连接，`WIFI_EVENT_STA_DISCONNECTED` 把站点标为已断开。

断开时，若已保存 SSID，且尝试计数低于 `MAX_RECONNECT_ATTEMPTS`（10000），状态变为 `RECONNECTING` 并启动 `wifi_reconnect_task`。该任务调用 `esp_wifi_disconnect()`，等待 1 秒，调用 `esp_wifi_connect()`，再等待 `WIFI_RECONNECT_INTERVAL_MS`（5000）。`esp_wifi_connect()` 返回 `ESP_OK` 时计数加一。10000 的上限在断开处理函数里检查，不在重连循环内部检查。连接成功后会停止重连任务。

NVS 初始化若返回 `ESP_ERR_NVS_NO_FREE_PAGES` 或 `ESP_ERR_NVS_NEW_VERSION_FOUND`，管理器会擦除 NVS 并再次初始化。

### UDP 回发从机

[`main/udp_comm.c`](main/udp_comm.c) 创建 `AF_INET` / `SOCK_DGRAM` 套接字，设置 `SO_BROADCAST`，把 `SO_RCVBUF` 和 `SO_SNDBUF` 设为 8192，并在配置的本地端口上绑定 `INADDR_ANY`。远端为 `255.255.255.255`、`0.0.0.0` 或字符串 `BROADCAST` 时，保存为 `INADDR_BROADCAST`。其他远端字符串交给 `inet_addr()`。

[`main/udp_task.c`](main/udp_task.c) 中的任务使用本地端口 4000、远端端口 4000、远端 `255.255.255.255`。启动时通过临时套接字发送一个探测数据报，载荷为 `CONNECTIVITY_TEST`，发送超时 2 秒。探测失败只记日志，接收循环仍会运行。

接收循环最多等待 10 ms。源地址与该任务中的 IPv4 字符串一致时，同样的字节发回源地址和源端口。其他源地址不回发。循环随后延时 1 ms。任务中的接收缓冲区为 64 字节。

`udp_comm_send()` 发往保存的远端。回发使用 `udp_comm_send_to()`。`udp_task_start()` 不会创建 `udp_send_task()`，对应队列也没有创建。正在运行的固件不会发送周期性心跳包。

`hello_world_main.c` 中的 Wi-Fi 状态任务每 2 秒查询一次。观察到的状态变为已连接时调用 `udp_task_start()`，变为已断开时调用 `udp_task_stop()`。`app_main` 自己的循环每 10 秒醒来一次，站点未连接时打印警告。关于 Ctrl+C 的日志指的是主机上的监视器会话。

### 日志内容

启动时 `print_chip_info()` 打印 `CONFIG_IDF_TARGET`、核心数、芯片报告的 Wi-Fi / BT / BLE / 802.15.4 特性标志、芯片版本、Flash 容量，以及 `esp_get_minimum_free_heap_size()`。

连接成功后，管理器打印站点 IPv4 地址、子网掩码、网关、AP 的 SSID、信道和 RSSI。连接路径还会打印工程配置中的 SSID，不会打印密码。分享日志前请去掉 SSID。

`app_main` 里不少 `ESP_LOGI` 字符串是中文。该文件的日志标签是 `main`。

## 模块

| 模块 | 作用 |
| --- | --- |
| [`main/hello_world_main.c`](main/hello_world_main.c) | `app_main`、芯片信息，以及负责启动和停止 UDP 的 Wi-Fi 状态任务 |
| [`main/wifi_manager.c`](main/wifi_manager.c)、[`main/wifi_manager.h`](main/wifi_manager.h) | 单一站点：连接、断开、状态、重连任务、已连接事件位 |
| [`main/event_handler.c`](main/event_handler.c)、[`main/event_handler.h`](main/event_handler.h) | `WIFI_EVENT`（任意 id）和 `IP_EVENT_STA_GOT_IP` |
| [`main/udp_comm.c`](main/udp_comm.c)、[`main/udp_comm.h`](main/udp_comm.h) | 套接字、`send`、`send_to`、`receive`、连通性探测、`stop` |
| [`main/udp_task.c`](main/udp_task.c)、[`main/udp_task.h`](main/udp_task.h) | 绑定、探测并回发的任务 |
| [`main/wifi_config.h`](main/wifi_config.h) | `YOUR_WIFI_SSID` 与 `YOUR_WIFI_PASSWORD` |

FreeRTOS 事件位 `WIFI_CONNECTED_BIT` 和 `WIFI_FAIL_BIT` 定义在 Wi-Fi 管理器头文件中。`wifi_manager_is_connected()` 读取 `WIFI_CONNECTED_BIT`。管理器在进程内保留一个站点 netif 和一套静态状态。

## 构建方法

本仓库实际记录的要求：

- ESP-IDF 5.4.2（[`sdkconfig`](sdkconfig) 文件头中的版本）
- CMake 3.16 或更高（[`CMakeLists.txt`](CMakeLists.txt)）
- 该 ESP-IDF 版本自带的 RISC-V 工具链（`riscv32-esp-elf-gcc`），因为已提交的目标是 ESP32-C6
- `sdkconfig` 中的 Flash 容量：2 MB（`CONFIG_ESPTOOLPY_FLASHSIZE="2MB"`）
- 分区表：单应用，`partitions_singleapp.csv`
- 控制台与监视器波特率：115200

```bash
idf.py set-target esp32c6
idf.py build
idf.py -p PORT flash monitor
```

烧录前在 [`main/wifi_config.h`](main/wifi_config.h) 中填写 SSID 和密码，并在 [`main/udp_task.c`](main/udp_task.c) 中填写回发对端。占位示例和端口表见 [README.zh-CN.md](README.zh-CN.md#config)。

总览中保留的入门文档：

- [ESP-IDF 5.4.2 ESP32-C6](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32c6/get-started/index.html)
- [ESP32 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)
- [ESP32-S2 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/get-started/index.html)

## 源码中的时间与尺寸常数

下表是 C 源码和 `sdkconfig` 里写出的延时和缓冲区大小，不是实测吞吐，也不是实测的关联耗时。

| 常数 | 取值 | 位置 |
| --- | --- | --- |
| Wi-Fi 状态轮询 | 2000 ms | `wifi_status_monitor_task` |
| `app_main` 空闲延时 | 10000 ms | `app_main` |
| 断开后的重连等待 | 1000 ms | `wifi_reconnect_task` |
| 重连间隔 | 5000 ms | `WIFI_RECONNECT_INTERVAL_MS` |
| 断开处理中的尝试上限 | 10000 | `MAX_RECONNECT_ATTEMPTS` |
| UDP 接收超时 | 10 ms | `udp_communication_task` |
| UDP 循环延时 | 1 ms | `udp_communication_task` |
| 探测发送超时 | 2 秒 | `udp_comm_check_network_connectivity` |
| 套接字发送与接收缓冲区 | 各 8192 字节 | `udp_comm_init` |
| UDP 任务栈深度 / 优先级 | 2048 / 10 | `udp_task_start` |
| 状态监视任务栈深度 / 优先级 | 2048 / 5 | `app_main` |
| 重连任务栈深度 / 优先级 | 4096 / 5 | `wifi_manager_start_reconnect_task` |

栈深度是 `xTaskCreate` 的第三个参数（单位是 `StackType_t`，不是字节）。

<a id="limits"></a>

## 已知限制

1. 载荷是明文 UDP。本仓库没有 TLS、没有应用层加密，也没有 OTA 客户端。
2. 正在运行的 UDP 任务只对编译进固件的一个 IPv4 对端、在端口 4000 上回发。它是该对端的从机。`udp_task_start()` 不会创建额外的发送任务。
3. `udp_comm.h` 把 `udp_comm_receive()` 描述为返回 `esp_err_t`，成功时为 `ESP_OK`。函数在成功时返回的是字节数。`ESP_ERR_TIMEOUT`（0x107）和 `ESP_ERR_INVALID_STATE`（0x103）是正数。`udp_communication_task` 把所有正返回值都当成长度，并在 64 字节缓冲区的该下标处写入 NUL。因此，针对“非期望端口”和“超时”的 `else if` 分支不会接到这两个正错误码。非期望源端口是在 `udp_comm_receive()` 内部拒绝的，此时数据报已经从套接字中取出。
4. 连通性探测只表示 `sendto` 接受了该数据报，不会等待回复。
5. [`pytest_hello_world.py`](pytest_hello_world.py) 是乐鑫 `hello_world` 的 pytest，它等待日志行 `Hello world!`。本应用的 `app_main` 不会打印这一行。
6. 已提交的 `sdkconfig` 只选择了 ESP32-C6。`idf.py set-target` 可以改目标；本说明不声称其他芯片上的结果。

## V1.0 说明中列出的后续事项

原先的 V1.0 说明把下列内容列为后续事项。它们没有在本仓库中实现：

- 会话使用 TLS
- OTA 升级
- 更丰富的配置项
- MQTT
- 电源管理调整

## 更新日志

### V1.0（2025 年 12 月 14 日）

- 本演示程序的首次记录版本。
- Wi-Fi 站点连接路径和重连任务。
- 带广播远端、连通性探测、以及对一个对端回发的 UDP 接收路径。
- 启动时的芯片信息和 Wi-Fi 状态日志。

本说明已按 `main/` 与 `sdkconfig` 核对。源码中不存在的数字（RAM 与 Flash 占用、加入 AP 的耗时、每 5 秒一次的心跳、Xtensa 工具链字符串，以及从 `hello_world` 示例抄来的芯片列表）不再沿用。

---

[项目总览](README.zh-CN.md) · [English](RELEASE_V1.0.en.md)
