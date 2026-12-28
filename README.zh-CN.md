# zmk-config-sofle

[English](./README.md) · **简体中文**

> **当前分支：** **`zmk-vial`** — ZMK + `tangbonze/zmk-vial`（Vial 协议支持）

**Sofle** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 显示 / 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-sofle/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | OLED + nice!view 双版本 |
| [`DYA`](https://github.com/tangbonze/zmk-config-sofle/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | OLED + nice!view 双版本 |
| **`zmk-vial`**（当前） | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置、双编码器按层改键 | OLED + nice!view 双版本 |

> **说明：** `fingerprint` 分支单独保留，在 DYA Studio 基础上包含实验性的 HLK-ZW0906 TouchPass 指纹模块支持。

## 关于 Sofle

[Sofle](https://github.com/josefadamcik/Sofle) 是 Josef Adamčík 设计的 58 键（6×4 + 拇指区）分体人体工学键盘，左右各带一枚 **EC11 旋转编码器**，支持 **0.91" SSD1306 OLED** 或 **nice!view** 显示屏。

| 项目 | 说明 |
| --- | --- |
| 微控制器 | nice!nano v2 / Pro Micro 兼容 nRF52840 |
| 配列 | 58 键（每半 6×4 + 5 枚拇指键）+ 双 EC11 编码器 |
| 显示 | 板载 0.91" SSD1306 OLED（128×32）**或** nice!view 扩展板 |
| 主从角色 | **左手 = 主机 (Central)**（USB/BLE/改键），**右手 = 从机 (Peripheral)** |
| 底灯 | 关闭（`CONFIG_ZMK_RGB_UNDERGLOW=n`） |

## 固件变体（`zmk-vial`）

前往 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `sofle_left_oled.uf2` | 左手（主机） | 板载 SSD1306 OLED（128×32） |
| `sofle_right_oled.uf2` | 右手（从机） | 板载 SSD1306 OLED（128×32） |
| `sofle_left_niceview.uf2` | 左手（主机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `sofle_right_niceview.uf2` | 右手（从机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `settings_reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 → 主机，右手 → 从机）。
3. 切换固件分支后若左右手无法配对，请先给两半各刷一次 `settings_reset`，再重新刷入正常固件。

> ⚠️ 请务必将**左手**固件刷到左手（主机），**右手**固件刷到右手（从机）。刷反会导致分体无法配对、键盘无响应。

## 使用 Vial（ZMK-Vial）

1. 分别刷入左右手固件（左手 = 主机，右手 = 从机）。
2. 用 **USB** 连接**左手**（`Sofle by Keebnerd`），打开 [Vial](https://vial.rocks/) 或 Vial 桌面客户端。 若需无线改键，配对蓝牙后可在支持 BLE 的 Vial 桌面版点击 **Connect Bluetooth**（已开启 `CONFIG_FT_VIAL_BLE=y`）。
- **键盘名称：** `Sofle by Keebnerd`（蓝牙名：`Sofle`，USB 厂商名：`Keebnerd`；定义文件：`config/ft_vial/sofle_choc/ft_vial_keyboard.h`）
- **编码器：** 支持在 Vial 的 **Encoders** 页面按层配置左右双 EC11 编码器
- **解锁组合键：** Vial 提示解锁时，按住左手左上角两颗键（默认 `` ` `` 和 `1`）

### Vial 功能
- 实时键位与层级编辑（写入 ZMK 运行时键位存储，USB 与蓝牙共用）
- **16 个宏**（1024 B）、**8 个 Tap Dance**、**8 个组合键**、**8 个 Key Override**
- 内置**矩阵测试（Matrix tester）**、蓝牙控制键（在 **User** 分类）及部分 QMK 设置

## 键位布局

键位图由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 自动生成，并通过 `.github/workflows/keymap_drawer.yml` 保持同步。
完整四层总图：[`keymap-drawer/sofle.svg`](keymap-drawer/sofle.svg)。

| 编号 | 层名 | 内容 | 触发方式 |
| --- | --- | --- | --- |
| 0 | `default` | 基础 QWERTY、数字行、拇指区（`RET` / `SPACE` / `lt 2 BSPC`） | 默认层 |
| 1 | `lower` | `F1`–`F12`、数字、符号、`&mo 0` 防锁死兜底 | 按住左手第 4 枚拇指键（`&mo 1`） |
| 2 | `raise` | 蓝牙槽位 0–4、导航键、剪贴板（`&mo 3` / `&mo 0`） | 按住右手第 1 枚（`&mo 2`）或第 2 枚（`&lt 2 BSPC`） |
| 3 | `adjust` | `F1`–`F12`、亮度、媒体、音量、`&bootloader`、`&out OUT_TOG` | 同时按住 `LOWER` + `RAISE`，或在 `raise` 层按 `&mo 3` |

**EC11 编码器：** 左手默认音量加/减（`C_VOL_UP` / `C_VOL_DN`），右手默认翻页上/下（`PG_UP` / `PG_DN`）。`DYA` 分支使用运行时可配的 `&rsr_left_vol` / `&rsr_right_pg`；`zmk-studio` 与 `zmk-vial` 分支使用 `&inc_dec_kp`（`zmk-vial` 可在 Vial 的 **Encoders** 页按层改键）。

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件编译

可直接前往 **Actions → 最新 `zmk-vial` 分支构建 → Artifacts → `zmk-firmware`** 下载 `.uf2` 固件。

本地编译（ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)）：
```bash
west init -l config
west update
west zephyr-export
# 按 build.yaml 参数编译（board: nice_nano//zmk）
```

## 上游依赖

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) (`main`)
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)

## 许可证

MIT
