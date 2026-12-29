# zmk-config-sofle

[English](./README.md) · **简体中文**

> **当前分支：** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

**Sofle** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

> **全分支通用特性：** 通过 [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) 默认启用 **蓝牙优先输出**（BLE 未连接时自动回退 USB，`&out OUT_TOG` 可运行时切换）；内置 [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid)（**USB Raw HID `0xFF69`**），支持在 **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 中自动识别机型/分支/版本与一键进 DFU。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-sofle/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，双 EC11 编码器 | OLED + nice!view 双版本 |
| **`DYA`**（当前） | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键/Tap Dance、运行时编码器、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | OLED + nice!view 双版本 |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-sofle/tree/zmk-vial) | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置、双编码器按层改键 | OLED + nice!view 双版本 |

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
| USB / BLE 名称 | 产品名：**`Sofle by Keebnerd`** · 厂商名：**`Keebnerd`** · 蓝牙短名：**`Sofle`** |

## 固件变体（`DYA`）

前往 **[GitHub Releases（`DYA-v1.1.5`）](https://github.com/tangbonze/zmk-config-sofle/releases/tag/DYA-v1.1.5)**、**[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 或 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `sofle_left_oled.uf2` | 左手（主机） | 板载 SSD1306 OLED（128×32） |
| `sofle_right_oled.uf2` | 右手（从机） | 板载 SSD1306 OLED（128×32） |
| `sofle_left_niceview.uf2` | 左手（主机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `sofle_right_niceview.uf2` | 右手（从机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `settings_reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 = 主机，右手 = 从机）。
3. 切换固件分支后若两半无法配对，请先在两半上刷写 `settings_reset.uf2`，再重新刷写正常固件。

> ⚠️ 请务必刷入对应半边的固件（左手 = 主机，右手 = 从机），主从刷反会导致键盘无响应。

## 使用 DYA Studio

1. 按主从角色刷写两半固件（左手 = 主机，右手 = 从机），在 Chrome/Edge（或 Android Chrome / iOS Bluefy）打开 <https://studio.dya.cormoran.works/>。
2. 通过 **USB（Web Serial）** 或 **蓝牙（Web Bluetooth）** 连接 **左手**（`Sofle by Keebnerd`）。
3. `CONFIG_ZMK_STUDIO_LOCKING=n` 保持 **默认免解锁**。

### DYA 扩展功能
- **键位编辑器**（带实时按键高亮）
- **运行时宏、组合键与 Tap Dance**（浏览器内修改，无需重编译）
- **BLE 连接管理**（重命名、切换、解除配对）
- **OS 识别与自动默认层**
- **设备设置**（待机/休眠时间同步到从机）
- **诊断工具：** 抖键检测、看门狗、电池历史曲线
- **运行时编码器：** 无需重新编译即可按层修改顺/逆时针动作
- **ZMK KeyTester（WebHID 物理矩阵测试）：** 用 USB 连接左手后打开
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-sofle>

> ⚠️ `cormoran/zmk`（`main+dya`）属于实验性分支；追求极致稳定建议使用默认的 `zmk-studio` 分支。

## 键位布局

由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 生成并通过 `.github/workflows/keymap_drawer.yml` 自动更新。
完整总览图：[`keymap-drawer/sofle.svg`](keymap-drawer/sofle.svg)。

| 索引 | 层名 | 内容 | 激活方式 |
| --- | --- | --- | --- |
| 0 | `default` | 基础 QWERTY、数字行、拇指键（`RET` / `SPACE` / `lt 2 BSPC`） | 默认基础层 |
| 1 | `lower` | `F1`–`F12`、数字、Shift 符号、`&mo 0` 返回 | 按住左手第 4 枚拇指键（`&mo 1`） |
| 2 | `raise` | 蓝牙配置档 0–4、方向导航、剪贴板快捷键（`&mo 3` / `&mo 0`） | 按住右手第 1 枚（`&mo 2`）或第 2 枚拇指键（`&lt 2 BSPC`） |
| 3 | `adjust` | `F1`–`F12`、亮度、媒体、音量、`&bootloader`、`&out OUT_TOG` | 同时按住 `LOWER` + `RAISE` 或在 `raise` 按 `&mo 3` |

**EC11 编码器：** 左手默认音量加/减（`C_VOL_UP` / `C_VOL_DN`），右手默认翻页（`PG_UP` / `PG_DN`）。

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件构建

预编译 `.uf2` 可在 [GitHub Releases（`DYA-v1.1.5`）](https://github.com/tangbonze/zmk-config-sofle/releases/tag/DYA-v1.1.5)、[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 或 **Actions → 最新 `DYA` 构建 → Artifacts → `zmk-firmware`** 下载。

使用 `cormoran/zmk`（`main+dya`）+ Zephyr 4.1 本地构建：
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## 依赖模块

- [cormoran/zmk](https://github.com/cormoran/zmk)（`main+dya` + Zephyr 4.1）
- DYA Studio 模块：`zmk-behavior-runtime-sensor-rotate`、`zmk-module-runtime-input-processor`、`zmk-module-ble-management`、`zmk-module-settings-rpc`、`zmk-feature-custom-settings`、`zmk-feature-os-detection`、`zmk-feature-default-layer`、`zmk-feature-runtime-macro`、`zmk-feature-runtime-combo`、`zmk-feature-runtime-tapdance`、`zmk-feature-device-info`、`zmk-feature-watchdog`、`zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester)（WebHID 物理矩阵测试）
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid)（`0xFF69` USB Raw HID）
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority)（默认蓝牙优先）

## 许可证

MIT
