# PixArt PAW3950DM-T5QU - ESB 分体鼠标 + 圆屏接收器

新建的独立方案文件夹，**未改动任何现有 GitHub 仓库 / 文件夹**（`prospector-mouse-dongle`、`my-prospector`、`moudabella` 等均保持原样，只读取复制）。

目标：用 `xiao_ble + PixArt PAW3950DM-T5QU` 做鼠标、`xiao_ble + 圆屏` 做接收器，走 **ESB 2.4G** 路线，达到和已验证的「xiao_ble+PMW3610 鼠标 / xiao_ble+圆屏接收器 / BLE GATT 路线 / 上电自动配对」一样可用的效果。

---

## 1. 硬件与协议栈

| 侧 | 芯片 / 部件 | 协议 |
|---|---|---|
| 鼠标（peripheral） | Seeed XIAO BLE = nRF52840；PixArt **PAW3950DM-T5QU**（配 LOAE-LSI1 透镜、paw3395-pcb 分线板）；3× Kailh 静音微动；ALPS EC05-E1220401 编码器 | `zmk,esb-split` 静态地址 → ESB PTX |
| 接收器（central） | Seeed XIAO BLE = nRF52840；ST7789V 1.69" 圆屏（280×240，SPI3 + MIPI DBI）；PWM 背光 | ESB PRX 主收 → **USB HID** 对 PC |

- 传感器接口：SPI2 @ 4MHz，SCK P1.13 / MOSI P1.15 / MISO P1.14，CS `&gpio1 12`，IRQ `&gpio1 11`，`cpi=1650`，`invert-x`。
- 驱动为 `badjeff/zmk-paw3950-driver`，封装 PixArt **NDA 闭源**静态库，仅 nRF52840 / Xiao BLE 测过。
- 圆屏沿用已验证项目的自包含 overlay（Zephyr 自带 `zephyr,mipi-dbi-spi` + `sitronix,st7789v`），**不依赖** `prospector-zmk-module`（badjeff 的 ESB 分支里该模块本来是注释掉的）。
- 版本栈：ZMK 0.4 / Zephyr 4.1，NCS 3.1.1（`sdk-nrf v3.1-branch+zmk-fixes`、`nrfxlib v3.1-branch`、`oberon-psa-crypto` / `mbedtls` ncs-v3.1.1），ZMK 用 `badjeff/zmk main` —— 与已验证的 BLE 方案**是同一个 fork**。

## 2. 与已验证方案的对照

| 维度 | 已验证 BLE GATT 方案 | 本 ESB 方案 |
|---|---|---|
| 传输 | ZMK 原生 BLE GATT split（私有服务 UUID、CCCD notify） | `zmk-feature-split-esb`（2Mbps、48B payload、硬件 ACK、600µs×3 重传、4 跳跳频） |
| 上电连上 | 需 bond / LTK / 定向广播；刷固件不清 NVS 才能秒连 | **静态地址，无配对**，上电即通；根本没有 bond 可丢 |
| 传感器 | PMW3610（开源驱动） | PAW3950DM-T5QU（NDA 闭源库） |
| 圆屏 GUI | `mouse_dongle_screen.c` 等 | **原样复制**，未改一行 |
| HID | Dongle USB HID | Dongle USB HID（相同） |
| 最小延迟 | 受连接间隔约束（7.5ms 起） | 1ms（USB-only ESB dongle） |

**为什么"自动上电配对"在 ESB 下反而更稳**：ESB 用 `base-addr-0/1` + `addr-prefix` 预定义 radio 地址和 pipe，双方字节一致即可通信，没有 SMP、没有 bond、没有 LTK、没有定向广播回连。你之前踩过的「刷 Dongle 要清 bond / 误刷 settings_reset 导致配对丢失」在 ESB 链路上从机制上不存在。

## 3. 关键改造点（相对已验证 BLE 方案）

1. `config/west.yml`：从 `badjeff/zmk-config @ esb-shield-only` 的清单精简而来，加入 `zmk-feature-split-esb`、NCS 3.1.1 全家桶和 `zmk-paw3950-driver`；移除 BLE 专用模块。
2. 两个 shield 的 `.conf`：`CONFIG_ZMK_BLE=n`、`CONFIG_ZMK_SPLIT_BLE=n`、`CONFIG_ZMK_SPLIT_WIRED=n`、`CONFIG_ZMK_SPLIT_ESB=y`；central `PERIPHERAL_COUNT=1`，peripheral `PERIPHERAL_ID=0`。
3. 两个 shield 的 `.overlay` 各加一个**字节一致**的 `esb_split { compatible = "zmk,esb-split"; ... }` 地址块 —— 这就是"配对"的全部内容。
4. `config/paw3950_dongle.keymap`：删掉 `&bt BT_SEL/CMD`、`&out OUT_TOG`，因为 `CONFIG_ZMK_BLE=n` 时 `zmk,behavior-bt` / outputs 行为不可用；**保留 9 键 / 4 层结构**，保证 peripheral 的 key position 映射不变。
5. `zephyr/module.yml` 里 `board_root: .`，让仓库根 `boards/shields/` 被 ZMK 构建发现（与 badjeff 的 zmk-config 一致）。
6. 输入链路不变：peripheral `zmk,input-split` 节点绑 `device = <&pd0>`，central `zmk,input-listener` 接收；按键位置由 split transport 自动转发。**ESB 只替换底层 transport**，所以圆屏 GUI 的 `INPUT_CALLBACK_DEFINE` 照常拿得到 `INPUT_BTN_0..4` 和 `INPUT_REL_X/Y/WHEEL`。

## 4. 编译与验证

本机**没有 west / Zephyr 环境**，所有编译走 GitHub Actions（`.github/workflows/build.yaml` 调 ZMK 官方 `build-user-config.yml`，`config_path: config`）。

新仓库：**https://github.com/latincompass/PixArt-PAW3950DM-T5QU-ESB**（`main`）。workflow 的 `on:` 含 `push` 和 `workflow_dispatch`，push 会直接触发编译，也可用 `workflow_dispatch`（HTTP 204）手动重跑。

**编译结果：已通过。** 最终 commit `3c283ec`，run `52420983369` → `success`，四个 job（Fetch Build Keyboards / 鼠标 Build / 圆屏 Dongle Build / Merge Output Artifacts）全部成功。产物 `firmware` 里只有两个 uf2，已放在本目录 `output/`：

| 固件 | 大小 | SHA256 |
|---|---|---|
| `PixArt-PAW3950DM-T5QU-mouse-ESB.uf2` | 190976 | `5df7dbb1…` |
| `PixArt-PAW3950DM-T5QU-dongle-ESB-roundLCD.uf2` | 610304 | `fda40035…` |

编译过程中修掉三处问题（均只改本新文件夹）：
1. `fault_recovery.c` 里未使用的 `#include <zmk/scanner_core.h>` — 该头来自未引入的 `prospector-zmk-module`，删除后不影响任何有效代码；
2. `CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` 未设值 → `.config` 出现空值行、生成的 `configs.c` 汇编报 `missing expression`；显式设为 `1`（badjeff 参考设 4，本方案单鼠标用 1）；
3. README 里"push 不触发编译"的旧经验只适用于 `Best-zmk-config-prospector`，本仓库 push 会触发。

**绝不要刷 settings_reset**；`output/` 里也确实没有这个文件。

## 5. 仍待实机验证的风险（编译通过 ≠ 一模一样成功）

1. **「ESB + 圆屏」组合作者没跑通过**：badjeff 的 `donki36_dongle.conf` 里 `prospector-zmk-module` 是注释状态，`donki36_donglx` 用 xiao_ble 但 overlay 无 display 节点。本方案首次把已验证圆屏 overlay 接到 ESB dongle 上，编译链路已打通，实机仍待确认。
2. **射频时隙与显示争用**：ESB 靠 MPSL 时隙访问 radio，LVGL 圆屏用 SPI3 + 专用显示线程；中断优先级与显示刷新是否互相干扰，只能实机确认。
3. **input-split 消息完整性**：`zmk,input-split` 的 relay 在 ESB transport 下能否完整传递 input 事件、GUI 的 CPS/POLL 统计是否仍准确，未经实机验证。
4. **版本 pin**：`badjeff/zmk main` 是滚动分支，与 NCS 3.1.1 / ZMK 0.4 的配套关系可能随上游提交变化；出问题时应把 revision 固定到已验证的 commit（本次成功编译对应 `badjeff/zmk main` 当时 HEAD）。
5. **PAW3950 驱动是闭源 NDA 库**，只保证 nRF52840；寄存器和 CPI 行为不可自行修改。

## 6. 刷机顺序

1. 鼠标 XIAO BLE 刷 `output/PixArt-PAW3950DM-T5QU-mouse-ESB.uf2`；
2. 接收器 XIAO BLE 刷 `output/PixArt-PAW3950DM-T5QU-dongle-ESB-roundLCD.uf2`；
3. 上电，两侧按预定义 ESB 地址自动建链，无需配对操作、无需刷鼠标侧清 bond；
4. 圆屏应显示左右键 / 滚轮 / 侧键 / 层 / 电量 / POLL / CPS 等既有 GUI 元素。

## 7. 来源

- 硬件/固件参考：`badjeff/olliebella`、`badjeff/paw3395-pcb`、`badjeff/zmk-config @ esb-shield-only`（`boards/shields/donki36/donki36_mou3_*`）、`badjeff/zmk-feature-split-esb`、`badjeff/zmk-paw3950-driver`。
- GUI / 圆屏 / keymap 复制自本工作区已验证的 `repos/prospector-mouse-dongle`、`repos/my-prospector/config`、`repos/moudabella/boards/shields/moudabella_dongle`。
