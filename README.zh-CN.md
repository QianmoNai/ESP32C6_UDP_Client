[English](README.md) | **简体中文**

# ESP32-C6 UDP 通信从机

面向 **ESP32-C6** 的 ESP-IDF 应用程序。固件以站点（STA）身份加入 Wi-Fi，随后作为 **UDP 回发从机**工作：监听来自一个已配置对端的数据报，并把该载荷发回发送方。

仓库中随源码提交的配置为 **ESP-IDF 5.4.2**、目标 `esp32c6`、**2 MB** Flash、单应用分区表。CMake 工程名是 `test1`。该配置里的串口监视波特率是 **115200**。

GitHub 默认展示英文总览 [README.md](README.md)。本文件是完整的中文总览。

## 固件实际做什么

[`main/`](main/) 下的源码包括入口、Wi-Fi 站点管理、Wi-Fi/IP 事件处理，以及 UDP 套接字。

- 站点模式。SSID 和密码来自 [`main/wifi_config.h`](main/wifi_config.h)。这两项由您自行填写；本文不收录具体凭据。
- 状态包括 `DISCONNECTED`、`CONNECTING`、`CONNECTED`、`RECONNECTING`。断开后会启动重连任务。
- 监视任务在状态变为已连接时启动 UDP 任务，在状态变为已断开时停止 UDP 任务。
- UDP 套接字绑定本地端口 **4000**，开启广播，发送和接收缓冲区各 8192 字节。
- UDP 任务启动时做一次连通性探测，然后只对一个对端做回发。
- 启动时打印芯片目标、核心数、特性标志、芯片版本、Flash 容量和最小空闲堆。`app_main` 的第一条信息日志是 `ESP32-C6 WiFi连接演示程序启动`（标签 `main`）。关联成功后，日志包含 IPv4 地址、子网掩码、网关、AP 名称、信道和 RSSI。

## UDP 行为

正在运行的任务是 [`main/udp_task.c`](main/udp_task.c) 中的 `udp_communication_task`。`udp_task_start()` 只创建这一个任务。

| 项目 | 当前源码中的取值 |
| --- | --- |
| 本地绑定 | `0.0.0.0:4000` |
| 初始化时的远端 | `255.255.255.255:4000`（广播） |
| 探测 | 任务启动时向该远端发送一个数据报，载荷为 `CONNECTIVITY_TEST`，发送超时 2 秒。探测失败只记日志，任务继续运行 |
| 回发对端 | `udp_communication_task` 里比较的一个 IPv4 地址。烧录前请改成您的主机地址 |
| 回发 | 收到的字节按该对端的源地址和源端口发回 |
| 其他发送方 | 源地址与对端不一致的数据报不会被回发 |
| 接收缓冲区 | 任务内为 64 字节。接收调用传入 `sizeof(buffer) - 1`，`udp_comm_receive()` 再按“给定长度减 1”读取 |
| 节奏 | 接收超时 10 ms，然后延时 1 ms 进入下一轮 |
| 未启动的发送任务 | 同文件中的 `udp_send_task()` 没有被启动。运行路径里没有周期性心跳包 |

`udp_comm_send()` 发往初始化时保存的广播地址。回发路径使用 `udp_comm_send_to()`，不走该广播地址。

[`main/udp_comm.h`](main/udp_comm.h) 的注释里有一个单播地址示例。任务并不使用那个示例。端口、广播远端和回发对端都在 [`main/udp_task.c`](main/udp_task.c) 中修改。

## 硬件

- 带 Wi-Fi 的 ESP32-C6 开发板。
- 用于下载和查看日志的 USB 串口，波特率 115200。
- 开发板能够加入的 Wi-Fi 网络。
- 若要观察回发，局域网上需要一台主机向开发板的 4000 端口发送 UDP。

<a id="config"></a>

## 配置

### Wi-Fi

在 [`main/wifi_config.h`](main/wifi_config.h) 中填写您自己的 SSID 和密码。[`main/hello_world_main.c`](main/hello_world_main.c) 把这两个宏映射为 `WIFI_SSID` 和 `WIFI_PASSWORD`。

```c
#define YOUR_WIFI_SSID "your_wifi_ssid"
#define YOUR_WIFI_PASSWORD "your_wifi_password"
```

请勿把真实凭据写入提交、Issue 或粘贴出来的日志。连接日志会打印 SSID。

### UDP 对端和端口

在 [`main/udp_task.c`](main/udp_task.c) 的 `udp_communication_task` 中修改：

- `local_port` 和 `remote_port`（当前源码均为 4000）
- `remote_ip`（用于探测和 `udp_comm_send()` 的广播地址）
- 决定是否回发时所比较的 IPv4 字符串

## 构建、烧录和监视

安装 ESP-IDF，并按您的开发板对应的入门文档操作。本仓库的 `sdkconfig` 记录的是 **5.4.2** 和 **esp32c6**：

- [ESP-IDF 5.4.2 ESP32-C6 入门指南](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32c6/get-started/index.html)
- [ESP32 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)
- [ESP32-S2 Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/get-started/index.html)

在仓库根目录、已导出 IDF 环境时执行：

```bash
idf.py set-target esp32c6
idf.py build flash monitor
```

`idf.py set-target` 会按您指定的芯片重写 `sdkconfig`。可执行文件名与 CMake 工程名一致，为 `test1`。

指定串口时：

```bash
idf.py -p PORT flash monitor
```

[`.devcontainer/`](.devcontainer/devcontainer.json) 中的可选开发容器基于 `espressif/idf` 镜像，并选用 ESP-IDF 扩展。

## 仓库文件

```text
├── CMakeLists.txt              ESP-IDF 工程文件（工程名 test1）
├── README.md                   英文总览（GitHub 默认页）
├── README.zh-CN.md             中文总览（本文件）
├── RELEASE_V1.0.en.md          V1.0 说明（英文）
├── RELEASE_V1.0.md             V1.0 说明（中文）
├── pytest_hello_world.py      乐鑫 hello_world 示例自带的 pytest 模板
├── sdkconfig                   已提交的配置：esp32c6、2 MB、115200
├── sdkconfig.ci                空文件
├── main
│   ├── CMakeLists.txt
│   ├── hello_world_main.c      app_main、芯片信息、Wi-Fi 状态监视
│   ├── wifi_config.h           SSID 与密码宏（需要您修改）
│   ├── wifi_manager.c          站点初始化、连接、状态与重连
│   ├── wifi_manager.h
│   ├── event_handler.c         WIFI_EVENT 与 IP_EVENT 处理
│   ├── event_handler.h
│   ├── udp_task.c              UDP 任务与回发循环
│   ├── udp_task.h
│   ├── udp_comm.c              UDP 套接字、探测、发送与接收
│   └── udp_comm.h
└── .devcontainer               可选的 espressif/idf 容器
```

## 文档索引

| 文档 | English | 简体中文 |
| --- | --- | --- |
| 项目总览 | [README.md](README.md) | [README.zh-CN.md](README.zh-CN.md) |
| V1.0 发布说明 | [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md) | [RELEASE_V1.0.md](RELEASE_V1.0.md) |

V1.0 说明补充了模块划分、重连时间以及限制。它描述的是本仓库中的 Wi-Fi 与 UDP 固件。

## 故障排除

**程序上传失败**

- 检查 USB 串口连接。运行 `idf.py -p PORT monitor` 并复位开发板，确认是否有日志输出。
- 下载波特率过高时，在 `idf.py menuconfig` 中调低后再试。

**Wi-Fi 无法保持连接**

- 检查 [`main/wifi_config.h`](main/wifi_config.h) 中的 SSID 和密码宏。
- 确认接入点在范围内且可用。密码不正确时表现为断开并进入重连。重连任务在 `esp_wifi_disconnect()` 之后等待 1 秒，调用 `esp_wifi_connect()`，再等待 5 秒。
- 当 NVS 分区没有空闲页或版本不匹配时，`wifi_manager_init()` 会擦除并重新初始化 NVS。

**收不到 UDP 回发**

- 确认主机防火墙放行 UDP 4000。
- 把主机的 IPv4 地址写入 [`main/udp_task.c`](main/udp_task.c) 中的对端比较，并从该地址向开发板的 4000 端口发送。
- 开发板只回复这个对端。连通性探测是发往 `255.255.255.255:4000` 的单个 `CONNECTIVITY_TEST` 数据报，并不是回发。
- `udp_comm_receive()` 成功时返回字节数，失败时返回 `esp_err_t`。其中若干错误码是正数，任务把所有正返回值都当成长度。细节见 [V1.0 说明](RELEASE_V1.0.md#limits)。

**`pytest_hello_world.py`**

该文件是乐鑫 `hello_world` 示例的 pytest，它等待日志行 `Hello world!`。本仓库的 `app_main` 不会打印这一行。文件里的多目标标记和 QEMU 用例来自该模板。

## 技术支持

- ESP-IDF 本身的问题： [esp32.com](https://esp32.com/) 论坛。
- ESP-IDF 的缺陷和功能请求： [espressif/esp-idf issues](https://github.com/espressif/esp-idf/issues)。
- 本仓库： [QianmoNai/ESP32C6_UDP_Client issues](https://github.com/QianmoNai/ESP32C6_UDP_Client/issues)。

分享日志前请去掉 SSID 以及其他网络细节。

## 许可证

本仓库没有 `LICENSE` 文件。[`main/hello_world_main.c`](main/hello_world_main.c) 和 [`pytest_hello_world.py`](pytest_hello_world.py) 带有乐鑫 `hello_world` 示例的 `SPDX-License-Identifier: CC0-1.0` 文件头。Wi-Fi 与 UDP 源码没有 SPDX 文件头。

---

[English](README.md) · [V1.0 notes](RELEASE_V1.0.en.md) · [V1.0 说明（中文）](RELEASE_V1.0.md)
