# `stlink` 速查笔记

## 简介

`stlink` 是一个跨平台的开源工具链（非单一可执行文件），用于通过 **ST-Link / ST-Link V2 / ST-Link V3** 调试器对 **STM32 / STM8** 等芯片进行固件烧写、读取与调试。它由 4 个独立 CLI 组成，安装后一同提供：

| 命令 | 作用 |
|---|---|
| `st-info` | 探测并读取已连接调试器与目标芯片的信息 |
| `st-flash` | 对片内 Flash 执行烧写、读取、整片擦除、复位 |
| `st-util` | 启动 GDB Server，供远程调试；兼带 SWO 串行 trace 输出 |
| `st-trace` | 独立的 SWO / ITM 串行 trace 采集工具 |

```bash
# Debian / Ubuntu
sudo apt install stlink-tools

# macOS
brew install stlink

# Arch Linux
sudo pacman -S stlink
```

## 常用参数

### `st-info`（信息查询）

- `--probe`：枚举所有已连接的 ST-Link，显示类型、序列号、固件版本
- `--descr`：目标芯片型号描述（如 `F103C8 Medium-density`）
- `--flash`：Flash 容量（字节）
- `--sram`：SRAM 容量（字节）
- `--pagesize`：Flash 页大小（字节）
- `--chipid`：芯片 ID
- `--serial`：ST-Link 适配器序列号
- `--connect-under-reset`：在复位状态下连接，常用于被读保护或程序跑飞的目标

### `st-flash`（烧写 / 读取 / 擦除）

| 子命令 / 参数 | 说明 |
|---|---|
| `write <文件> <地址>` | 将文件烧写到指定 Flash 地址 |
| `read <文件> <地址> <大小>` | 从目标地址读取指定字节数到文件 |
| `erase` | 整片擦除（Mass Erase） |
| `reset` | 仅复位目标芯片 |
| `--reset` | 烧写等操作完成后自动复位 |
| `--format=<格式>` | 指定输入文件格式：`binary`（默认）、`ihex`/`hex`、`srec` |
| `--freq=<kHz>` | SWD 时钟频率，连接不稳时可降低，如 `--freq=100` |
| `--serial=<序列号>` | 同时插多根 ST-Link 时按序列号选择目标适配器 |
| `--connect-under-reset` | 复位期间连接，处理无法进入调试模式的芯片 |
| `--flash=n[k]` | 手动覆盖 Flash 容量，如 `--flash=64k` |
| `--opt` | 优化校验速度（降低校验可靠性，慎用） |
| `--debug` | 输出详细调试日志 |

### `st-util`（GDB Server）

- `-p, --port <端口>`：GDB Server 监听端口，**默认 `4242`**
- `-s, --semihosting`：使能半主机（semihosting）支持
- `-t, --trace`：使能 SWO trace
- `-f, --freq <kHz>`：SWO 采样频率，须与目标实际 SWO 频率匹配
- `-m, --multiplex`：半主机多路复用模式
- `--connect-under-reset`：复位期间连接
- `--serial <序列号>`：多适配器时选择指定设备

## 示例

### 1. 探测当前连接的调试器

```bash
st-info --probe
```

说明：最常用的第一步。成功时列出每个 ST-Link 的序号、类型与固件版本；无设备时报 `No ST-LINK detected`。

### 2. 查看目标芯片型号与 Flash 容量

```bash
st-info --descr
st-info --flash
st-info --pagesize
```

说明：烧写前先用 `--descr` 确认芯片型号、用 `--flash` 确认容量，避免把容量参数或烧写地址设得超过物理 Flash。

### 3. 烧写裸机固件到主 Flash 起始地址

```bash
st-flash --reset write build/fw.bin 0x08000000
```

说明：`0x08000000` 是 STM32 主 Flash 的起始映射地址。烧写完成后自动复位芯片；若想先看到校验结果再复位，可去掉 `--reset`。

### 4. 读取 Flash 做固件备份

```bash
st-flash read backup.bin 0x08000000 0x40000
```

说明：把从 `0x08000000` 开始的 `0x40000`（256 KB）内容导出到 `backup.bin`，用于出厂固件备份或逆向分析。

### 5. 整片擦除目标芯片

```bash
st-flash erase
```

说明：对 Flash 执行 Mass Erase。适用于芯片被读保护、或想彻底清空后重新烧写的场景；擦除后芯片内容不可恢复。

### 6. 多适配器场景下指定设备烧写

```bash
st-flash --serial 483f6b06474829 --reset write build/fw.bin 0x08000000
```

说明：桌面同时插了多根 ST-Link 时，先用 `st-info --probe` 查到目标适配器的序列号，再通过 `--serial` 精确定位，避免烧错芯片。

### 7. 启动 GDB Server 并用 GDB 在线调试

```bash
st-util -p 4242
```

再另开终端连接：

```bash
arm-none-eabi-gdb build/fw.elf
```

```bash
(gdb) target extended-remote :4242
(gdb) load
(gdb) continue
```

说明：`st-util` 启动后在本地 `4242` 端口提供 GDB 远程调试服务，`load` 将程序下载到目标，`continue` 恢复运行；支持打断点、单步、读写寄存器与内存。

### 8. 使用 Intel HEX 格式烧写

```bash
st-flash --format=ihex write build/fw.hex 0x08000000
```

说明：带地址信息的 HEX/SREC 文件需显式指定 `--format`；旧版本仅支持 `binary`，若报格式错误先确认工具版本（`st-flash --version`）。

## 注意事项

- **不是单条命令**：`stlink` 是工具集名称，实际需按用途调用 `st-info` / `st-flash` / `st-util` / `st-trace`，不存在 `stlink xxx` 这种写法。
- **Linux 权限**：需正确安装 udev 规则。用发行版包安装（如 `stlink-tools`）通常会带上；若报 `open device ... Permission denied`，确认当前用户已加入相应组（如 `plugdev`），并重新插拔调试器。
- **地址从何而来**：默认以 `0x08000000` 为 STM32 主 Flash 起始地址，具体型号的 Flash 起点与容量以数据手册为准；`write`/`read` 越界会直接失败。
- **烧写前的擦除行为**：`st-flash write` 会先擦除目标区域（旧版本甚至整片擦除）。若希望目标区域完全干净，可先执行 `st-flash erase` 再 `write`。
- **敏感区域勿乱烧写**：Option Bytes、OTP、System Memory（Bootloader）等特殊区域地址填错或写错会永久影响芯片启动，操作前务必核对地址与数据。
- **读保护与复位连接**：目标开了 RDP 读保护或程序跑飞导致连接失败时，可加 `--connect-under-reset`；解除读保护通常会触发整片擦除，先备份固件。
- **调试器固件过旧**：官方 ST-Link 固件版本太老或升级失败时建议用 ST 官方工具（STM32CubeProgrammer）升级；部分“克隆版” ST-Link 存在兼容问题。
- **单一设备占用**：同一根 ST-Link 同一时刻只能被一个工具占用。`st-util` 正在调试时不要再并行执行 `st-flash`；调试结束后（退出 GDB）再烧写。
- **SWD 连接不稳定**：线材过长或目标供电不足时，报错多为同步/握手失败，可降低频率重试：`--freq=100`。
- **版本差异**：不同小版本（0.7 / 1.x / 2.x）的参数细节存在差异，本地以 `st-flash --help`、`st-info --help` 的实际输出为准。

## 核心要点汇总

- `stlink` 由 4 个命令组成：`st-info`（查信息）、`st-flash`（烧读擦）、`st-util`（GDB 调试）、`st-trace`（SWO 采集）。
- 烧写典型流程：`st-info --probe` 确认设备 → `st-info --flash` 确认容量 → `st-flash --reset write <固件> 0x08000000`。
- 备份固件用 `st-flash read <文件> <地址> <大小>`；彻底清空用 `st-flash erase`。
- 在线调试：`st-util` 起服务后，`arm-none-eabi-gdb` 里执行 `target extended-remote :4242` 即可连接。
- 出错优先排查：udev 权限、调试器固件版本、SWD 频率、Flash 容量与读保护状态。