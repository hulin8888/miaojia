# InkSight 墨水屏项目 - 成功配置记录

> 日期: 2026-05-31 | 状态: ✅ 已验证正常工作

---

## 1. 项目概述

**项目名称**: InkSight 墨水屏驱动 (基于墨鱼开源项目)

**源码来源**: `C:\Users\HL\Hobby\模型图纸\电器项目\墨水屏项目\墨鱼墨水屏项目\inksight-main\firmware\`

**编译工作目录**: `C:\Users\HL\CodeBuddy\Claw\inksight_fw\` (从中文路径复制到纯英文路径)

**功能**: ESP32 驱动 4.2寸电子墨水屏，提供 WiFi 配网、远程图像推送、日历显示等功能。

---

## 2. 硬件配置

### 核心硬件
| 组件 | 型号 |
|------|------|
| MCU | ESP32-WROOM-32E (ESP32-D0WDQ6) |
| 屏幕 | 中景园 4.2" 三色电子墨水屏 (400×300) |
| 驱动IC | SSD1683 |
| Flash | 4MB |

### 引脚接线（JCALENDAR 配置）

**⚠️ 这是经过验证可用的引脚接线，不要改动！**

| 信号 | GPIO | 说明 |
|------|------|------|
| BUSY | GPIO4 | 屏幕忙信号 |
| RST | GPIO16 | 屏幕复位 |
| DC | GPIO17 | 数据/命令选择 |
| CS | GPIO5 | SPI片选 |
| SCK | GPIO18 | SPI时钟 |
| SDA (MOSI) | GPIO23 | SPI数据 |
| VCC | 3.3V | 电源 |
| GND | GND | 地线 |

### 附加引脚
| 功能 | GPIO |
|------|------|
| 电池检测 | GPIO32 |
| 配网按钮 | GPIO14 |
| LED指示灯 | GPIO22 |

---

## 3. 编译配置

### 编译环境 (PlatformIO)

**需要安装的工具**:
```bash
pip install platformio
```

### 目标环境

```
环境名: jcalendar_42_wroom32e
开发板: esp32dev (ESP32-WROOM-32E)
```

### 关键编译宏

```
-DBOARD_PROFILE_JCALENDAR
-DEPD_WIDTH=400
-DEPD_HEIGHT=300
-DEPD_PANEL_42_SSD1683_BW
-DEPD_BPP=2
-DALLOW_INSECURE_FALLBACK=0
```

### 关键 platformio.ini 配置

```ini
[common]
platform = espressif32
framework = arduino
monitor_speed = 115200
board_build.partitions = min_spiffs.csv
board_build.filesystem = littlefs
extra_scripts = post:merge_firmware.py
lib_deps =
    zinggjm/GxEPD2@^1.5.0
    adafruit/Adafruit GFX Library@^1.11.0
    links2004/WebSockets@^2.6.1
```

### 编译命令

```bash
cd C:\Users\HL\CodeBuddy\Claw\inksight_fw
pio run -e jcalendar_42_wroom32e
```

输出文件:
- `firmware.bin` (1.05 MB) — 应用程序
- `firmware_merged.bin` (1.11 MB) — 合并固件 (bootloader + partitions + app + littlefs)

---

## 4. 刷写命令

使用 esptool 刷写完整固件 (地址 `0x0`):

```bash
esptool --chip esp32 --port COM3 --baud 921600 write_flash -z \
  --flash_mode dio --flash_freq 40m --flash_size 4MB \
  0x0 firmware_merged.bin
```

**⚠️ 必须刷 `firmware_merged.bin` (从地址 `0x0` 开始)，而不是单独的 `firmware.bin`！**

### 验证命令

```bash
python read_serial.py
```

正常启动日志应包含:
```
EPD ready
Setup screen shown
AP started: InkSight-XXXX
IP: 192.168.4.1
```

---

## 5. 使用说明

1. 上电后屏幕显示配网界面
2. 手机连接 WiFi 热点 `InkSight-XXXX`
3. 浏览器访问 `192.168.4.1` 配置 WiFi
4. 配网成功后屏幕显示当前时间和墨水屏模式

---

## 6. 故障排查记录

### ❌ 问题1: Arduino IDE 编译 → 黑屏 + 无热点

**现象**: 用 Arduino IDE 编译刷入后，屏幕黑屏，没有 WiFi 热点。

**根因**: Arduino IDE 编译不会自动打包 SPIFFS/LittleFS 数据分区。InkSight 固件依赖 LittleFS 分区存放配网页和字体数据，缺少该分区的固件启动后直接崩溃。

**解决**: 必须使用 PlatformIO 编译，它会自动通过 `merge_firmware.py` 合并 bootloader + partitions + app + littlefs 数据为完整固件。

### ❌ 问题2: ESP32_WROOM32E 引脚配置 → 硬件不匹配

**现象**: 官方预编译的 WROOM32E 固件引脚与 J-Calendar 硬件不同。

**官方 WROOM32E 引脚** (不适用于此硬件):
```
MOSI=14, SCK=13, CS=15, DC=27, RST=26, BUSY=25
```

**J-Calendar 引脚** (正确):
```
MOSI=23, SCK=18, CS=5, DC=17, RST=16, BUSY=4
```

**解决**: 使用 `jcalendar_42_wroom32e` 编译环境，宏定义 `BOARD_PROFILE_JCALENDAR`。

---

## 7. 关键发现总结

| 要点 | 详情 |
|------|------|
| 编译工具 | 必须用 **PlatformIO**，不能用 Arduino IDE |
| 固件文件 | 必须刷 **firmware_merged.bin**，刷写地址 **0x0** |
| 目标环境 | **jcalendar_42_wroom32e** |
| 引脚配置 | **BOARD_PROFILE_JCALENDAR** (不同于默认 WROOM32E) |
| 分区表 | **min_spiffs.csv** + **littlefs** 文件系统 |
| 源码路径 | 从中文路径复制到英文路径避免编译问题 |

---

## 8. 文件索引

| 文件 | 说明 |
|------|------|
| `inksight_fw/` | PlatformIO 项目完整源码 (可编译) |
| `inksight_fw/platformio.ini` | 编译配置 |
| `inksight_fw/src/config.h` | 引脚定义和显示配置 |
| `inksight_fw/.pio/build/jcalendar_42_wroom32e/firmware_merged.bin` | **可直接刷入的固件** |
| `inksight_fw/merge_firmware.py` | 固件合并脚本 |
| `inksight_fw/partitions/min_spiffs.csv` | Flash分区表 |
| `epaper_test/read_serial.py` | 串口日志读取工具 |
| `epaper_test/inksight_ssd1683.bin` | 官方WROOM32E固件 (引脚不同) |
