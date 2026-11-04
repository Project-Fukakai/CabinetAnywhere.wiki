# 控制器与读卡器兼容性

本页汇总公开的 maimai DX 控制器项目（2026-11）以及它们如何接入本项目的技术栈。具体接线步骤见[串口硬件](Guide-Hardware)。

兼容性由两个事实决定：

1. CabinetAnywhere 取代 daemon 与注入器；输入来源包括**键盘**、托管的 **`mai2io.dll`**（segatools ABI）、托管的 **`aimeio.dll`**，以及内置的串口触摸/读卡器。
2. 街机的触摸与 LED 是**串口设备**（15070 触摸面板、837-15070-04 灯板，COM3/COM4 与 COM21/COM23）。游戏本身不直接打开这些端口；本项目内置可选串口桥，也可以由托管 `[mai2io]` / `[aimeio]` DLL 接管。

## 兼容性矩阵

| 项目 | 接口 | 按键 | 触摸 | LED | Aime |
|---|---|---|---|---|---|
| [whowechina/mai_pico](https://github.com/whowechina/mai_pico) | HID 键盘 **或** HID 手柄 + 3 个 COM 口（触摸 / LED 走 Mai2Touch 协议） | ✅ 键盘模式 | ✅ `touchSerial` | ✅ `ledSerial` 转发到它的灯板 | ✅ `aimeSerial` 接第 4 个 CDC 口（aic_pico 固件模拟 TN32MSEC003S） |
| [ADX-Controller（yuan）](https://github.com/maimai-dx/ADX-Controller-Guide) | HID **或** IO4 固件 + `adx_mai2io.dll` + COM3（触摸）+ COM21（LED） | ✅ `adx_mai2io.dll` 或键盘 | ✅ `touchSerial` | ✅ `ledSerial` 转发（COM21） | ⚠️ 自带读卡器 / segatools 卡 |
| [adx-mai2io-dll](https://github.com/alfredodeux/adx-mai2io-dll)（辅助） | 标准 `mai2io.dll` + 配套 server 程序 | ✅ 直接可用 | ❌（DLL 只暴露按键） | ❌ | — |
| [HINATA / HINATA Lite](https://hinata.neri.moe) | USB CDC 读卡器（SEGA 官方协议）**或** AimeIO DLL（`hinata.dll`，AimeIO 需固件 ≥ 2025052500） | — | — | — | ✅ `aimeSerial`（串口模式）· ✅ `[aimeio] path=hinata.dll`（AimeIO，实测 ABI 0x0100） |
| [CARDOLLER](https://manual.evilleaker.com/peripherals/cardreader/cardoller)（evilleaker，已停售） | 运行 **aic_pico** 固件的 USB 读卡器（`aic_pico.uf2`），CLI 口切换 Aime 模式 | — | — | — | ✅ `aimeSerial`（Aime 口，`aimeBaud = 0`） |
| [Sucareto/Mai2Touch](https://github.com/Sucareto/Mai2Touch) | Arduino 固件，串口 15070 触摸 + LED | — | ✅ `touchSerial` | ✅ `ledSerial` 转发（COM21/23） | — |
| [HastuneMiku0321/dkmaiproj](https://github.com/HastuneMiku0321/dkmaiproj) | MPR121 + Arduino，Mai2Touch 衍生串口 | — | ✅ `touchSerial` | ✅ `ledSerial` 转发（COM21/23） | — |
| [Nat-Lab/aimeio-pcsc](https://github.com/Nat-Lab/aimeio-pcsc) | 标准 `aimeio.dll`（PC/SC） | — | — | — | ✅ `[aimeio]` |
| [MoeGrid/pn532_aimeio](https://github.com/MoeGrid/pn532_aimeio) | 标准 `aimeio.dll` | — | — | — | ✅ `[aimeio]` |
| [yyyr-p/AimeInterfaceProvider-iOS](https://github.com/yyyr-p/AimeInterfaceProvider-iOS) / [hinata_go](https://github.com/Project-HINATA/hinata_go) | 手机读卡器（aimeio 兼容） | — | — | — | ✅ `[aimeio]` |

图例：✅ 当前可直接使用 · ⚠️ 需要适配或换一条读卡路径 · ❌ 未实现。LED 转发一行是协议级验证，尚未在真实灯板上实测。

## 为什么 HID 键盘类控制器能直接工作

mai_pico 的 NKRO 模式发出的正是 segatools 键位，也是 CabinetAnywhere 的默认键位：

```
key1：W E D C X Z A Q = 环键，3 = Select，F1 = Test，F2 = Service，F3 = Coin
key2：小键盘 8 9 6 3 2 1 4 7 = 环键，* = Select，F1/F2/F3 同上
```

这与 Mod 轮询的 `[button]` / `[io4]` 绑定完全相同（见[按键对照](Reference-Keys)），所以键盘模式下的 mai_pico 就等同于一个键盘：环键、Select、Test、Service、Coin 全部可用。唯一需要注意的是焦点——Mod 读取 Unity 输入，游戏窗口必须在前台。

`adx_mai2io.dll` 走另一条路：它是标准 `mai2io.dll`，由 Mod 托管：

```toml
[mai2io]
path = "adx_mai2io.dll"
```

按它的 README 先启动 `adx-{io4,hid}-server.exe`。DLL 提供的 `opbtns` / `gamebtns` 会经过与键盘相同的 router 写入 Host 的 input unit。

## 串口桥的实现

`[cabinetanywhere]` 内置了触摸与读卡器的串口输入，上面表格里的串口项目因此可用：

```toml
[cabinetanywhere]
touchSerial   = "COM3"   # 1P 15070 触摸面板（Arduino / Mai2Touch / mai_pico / ADX）
touchSerial2p = "COM4"   # 可选 2P
touchBaud     = 9600
aimeSerial    = "COM1"   # SG-NFC 读卡器（PN532 / FeliCa 或 MIFARE）
aimeBaud      = 115200
```

环境变量覆盖：`CABINETANYWHERE_TOUCH_SERIAL`、`CABINETANYWHERE_TOUCH_SERIAL_2P`、`CABINETANYWHERE_AIME_SERIAL`。

**触摸**：先发 `{RSET}` 再发 `{STAT}`，把面板的 9 字节 `(…7 bytes…)` 帧解码成 34 区 mask，通过与键盘相同的 `Manager.InputManager.SetNewTouchPanel` 注入。若 1 秒内没有新帧，键盘触摸自动接管，面板掉线只是退回原行为，不会让触摸失效。

**Aime**：读卡器原本是 daemon 的职责，所以 Mod 扮演 host：SG-NFC 帧（`0xE0` 同步、`0xD0` 转义、校验和），`GET_FW_VERSION` → `RADIO_ON` → `POLL`；FeliCa 卡使用 IDm 的十进制形式（私服约定），经典 Aime 卡走 `MIFARE_SELECT` → `SET_KEY_AIME` → `READ_BLOCK(2)`，取块尾 10 字节 BCD 作为 20 位 Access Code。读到的卡通过 `AimeIoHost` 进入托管 bridge，与虚拟卡同一条路径。

**LED**：游戏内的 `Comio` host 由进程内虚拟灯板维持（`Io/VirtualLedBoard` 应答 RESET / BOARD_INFO / PROTOCOL_VER / EEPROM 读写，SDEZ 完成 LED 初始化后持续输出真实 LED 帧）。这些帧会进入 trace 和托管的 `[mai2io]` LED sink；配置 `ledSerial` / `ledSerial2p` 后，同一批 wire 字节会转发给真实 BD15070-4 灯板。

**读卡器灯**：Host 记录游戏设置的 RGB 颜色，串口读卡器通过 SG-NFC `0x81`（地址 `0x08`）收到它。

**Wine 注意**：Wine 的 COM 层需要真实 tty。Linux / macOS 的 pty 对会被拒绝（实测 `IOException: Request not supported`），请使用 CH340 / CP2102 / FTDI 之类的 USB 串口，并链接进 prefix：

```sh
ln -sf /dev/tty.usbserial-XXXX "$WINEPREFIX/dosdevices/com3"
ln -sf /dev/tty.usbserial-YYYY "$WINEPREFIX/dosdevices/com1"
```

## Aime 读卡器

两类读卡器都支持：

- **带 `aimeio.dll` 的**（PC/SC、PN532、手机桥接等）走 `[aimeio] path=…`，版本协商与 segatools 一致：AimeIO 1.0.0 / 1.0.1，未报告版本按 1.0.0 处理，`>= 2.0` 拒绝；只导出 1.0.0 必需符号的 DLL 也能加载。
- **串口读卡器**（HINATA、mai_pico / aic_pico、CARDOLLER、Arduino-Aime-Reader 等）走 `aimeSerial`，由 Mod 扮演 daemon 的 host 侧，支持 FeliCa 与 MIFARE。配置与端口识别见[串口硬件](Guide-Hardware)。

未配置任何读卡器时，仍然可以使用内置虚拟卡（长按回车刷卡，松开拔卡）。
