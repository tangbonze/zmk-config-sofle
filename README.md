# zmk-config-sofle

**English** · [简体中文](./README.zh-CN.md)

> **Current branch:** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

Unified ZMK firmware repository for the **Sofle** split keyboard, maintained across three branches: **`zmk-studio`** (default), **`DYA`**, and **`zmk-vial`**.

> **Common across all branches:** **BLE-preferred output** by default via [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) (automatic USB fallback whenever BLE is disconnected; `&out OUT_TOG` switches at runtime), plus **USB Raw HID (`0xFF69`)** via [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid) for automatic detection, version checking, and one-click DFU in **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**.

## Firmware Branches & Comparison

| Branch | ZMK Base | Configurator | Connection | Key Features | Variants |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (default)`](https://github.com/tangbonze/zmk-config-sofle/tree/zmk-studio) | Official ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB (unlocked by default) | Stable official ZMK release, visual keymap & layer editing, dual EC11 encoders | OLED + nice!view |
| **`DYA`** (current) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB & Web Bluetooth | Runtime macros/combos/tap dance, runtime encoders, BLE profile manager, OS detection & auto default layer, chatter diagnostics, watchdog, battery history, ZMK KeyTester (WebHID) | OLED + nice!view |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-sofle/tree/zmk-vial) | Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial desktop | USB + BLE (Vial desktop) | QMK/Vial-compatible keymap, 16 macros, 8 tap dances, 8 combos, 8 key overrides, matrix tester, QMK settings, per-layer encoder remapping | OLED + nice!view |

> **Note:** The `fingerprint` branch is preserved separately with experimental HLK-ZW0906 TouchPass fingerprint support on top of DYA Studio.

## About Sofle

[Sofle](https://github.com/josefadamcik/Sofle) is a 58-key (6×4 + thumb cluster) split ergonomic keyboard designed by Josef Adamčík, featuring one **EC11 rotary encoder per half** and optional **0.91" SSD1306 OLED** or **nice!view** displays.

| Item | Detail |
| --- | --- |
| Microcontroller | nice!nano v2 / Pro Micro footprint nRF52840 |
| Layout | 58 keys (6×4 + 5 thumb keys per half) + 2× EC11 encoders |
| Display | Onboard 0.91" SSD1306 OLED (128×32) **or** nice!view adapter |
| Split Role | **Left = Central** (USB/BLE/configurator), **Right = Peripheral** |
| Underglow | Disabled (`CONFIG_ZMK_RGB_UNDERGLOW=n`) |
| USB / BLE Name | Product: **`Sofle by Keebnerd`** · Manufacturer: **`Keebnerd`** · BLE: **`Sofle`** |

## Firmware Variants (`DYA`)

Download from **[GitHub Releases (`DYA-v1.1.5`)](https://github.com/tangbonze/zmk-config-sofle/releases/tag/DYA-v1.1.5)**, **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**, or **GitHub Actions → latest run → Artifacts → `zmk-firmware`**:

| Artifact | Half | Description |
| --- | --- | --- |
| `sofle_left_oled.uf2` | Left (central) | Onboard SSD1306 OLED (128×32) |
| `sofle_right_oled.uf2` | Right (peripheral) | Onboard SSD1306 OLED (128×32) |
| `sofle_left_niceview.uf2` | Left (central) | nice!view adapter (SSD1306 disabled) |
| `sofle_right_niceview.uf2` | Right (peripheral) | nice!view adapter (SSD1306 disabled) |
| `settings_reset.uf2` | Either half | Clear saved pairing & runtime settings |

### Flashing Steps
1. Connect one half over USB and double-tap the Reset button to enter UF2 bootloader mode.
2. Drag the matching `.uf2` file onto the mounted USB drive (left = central, right = peripheral).
3. If the halves fail to pair after switching firmware branches, flash `settings_reset.uf2` on both halves first, then re-flash the normal firmware.

> ⚠️ Always flash each half's matching file (left = central, right = peripheral). Swapping central/peripheral firmware leaves the keyboard unresponsive.

## Using DYA Studio

1. Flash both halves (left = central, right = peripheral) and open <https://studio.dya.cormoran.works/> in Chrome/Edge (or Android Chrome / iOS Bluefy).
2. Connect to the **left half** (`Sofle by Keebnerd`) via **USB (Web Serial)** or **Bluetooth (Web Bluetooth)**.
3. `CONFIG_ZMK_STUDIO_LOCKING=n` keeps Studio **unlocked by default**.

### DYA Extended Features
- **Keymap Editor** with live key highlighting
- **Runtime Macros, Combos & Tap Dance** edited in browser without reflashing
- **BLE Connection Management** (rename, switch, unpair profiles)
- **OS Detection & Automatic Default Layer**
- **Device Settings** (idle/sleep timeouts synced to peripheral half)
- **Diagnostics:** chatter detection, watchdog, battery history
- **Runtime Encoders:** remap CW/CCW actions per layer without rebuilding firmware
- **ZMK KeyTester (WebHID Physical Matrix):** connect the left half via USB and open
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-sofle>

> ⚠️ `cormoran/zmk` (`main+dya`) is experimental; if stability matters most, use the default `zmk-studio` branch.

## Keymap Layout

Generated by [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) and automatically updated by `.github/workflows/keymap_drawer.yml`.
Full combined diagram: [`keymap-drawer/sofle.svg`](keymap-drawer/sofle.svg).

| Index | Layer | Contents | Activation |
| --- | --- | --- | --- |
| 0 | `default` | Base QWERTY, number row, thumbs (`RET` / `SPACE` / `lt 2 BSPC`) | Base layer |
| 1 | `lower` | `F1`–`F12`, numbers, shifted symbols, `&mo 0` escape | Hold left thumb #4 (`&mo 1`) |
| 2 | `raise` | BT profiles 0–4, navigation, clipboard (`&mo 3` / `&mo 0`) | Hold right thumb #1 (`&mo 2`) or #2 (`&lt 2 BSPC`) |
| 3 | `adjust` | `F1`–`F12`, brightness, media, volume, `&bootloader`, `&out OUT_TOG` | Hold `LOWER` + `RAISE` or `&mo 3` on `raise` |

**EC11 encoders:** Left defaults to Volume Up/Down (`C_VOL_UP` / `C_VOL_DN`); right defaults to Page Up/Down (`PG_UP` / `PG_DN`).

**Default layer (`default`)**

![default layer](keymap-drawer/layers/default.svg)

**LOWER layer (`lower`)**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE layer (`raise`)**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST layer (`adjust`)**

![adjust layer](keymap-drawer/layers/adjust.svg)

## Firmware Build

Prebuilt `.uf2` files are available under [GitHub Releases (`DYA-v1.1.5`)](https://github.com/tangbonze/zmk-config-sofle/releases/tag/DYA-v1.1.5), [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/), or **Actions → latest `DYA` run → Artifacts → `zmk-firmware`**.

To build locally with `cormoran/zmk` (`main+dya`) + Zephyr 4.1:
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## Dependencies

- [cormoran/zmk](https://github.com/cormoran/zmk) (`main+dya` + Zephyr 4.1)
- DYA Studio modules: `zmk-behavior-runtime-sensor-rotate`, `zmk-module-runtime-input-processor`, `zmk-module-ble-management`, `zmk-module-settings-rpc`, `zmk-feature-custom-settings`, `zmk-feature-os-detection`, `zmk-feature-default-layer`, `zmk-feature-runtime-macro`, `zmk-feature-runtime-combo`, `zmk-feature-runtime-tapdance`, `zmk-feature-device-info`, `zmk-feature-watchdog`, `zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester) (WebHID physical matrix)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid) (`0xFF69` USB Raw HID)
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority) (BLE-preferred output)

## License

MIT
