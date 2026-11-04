# 串口硬件

CabinetAnywhere 直接接管真实硬件：Mod 自己打开串口，游戏本身不碰 COM 口。所以**不需要** segatools 的 `[aime] enable = 0`，也不需要管理员权限。

## 串口速查

| 硬件 | 配置键 | 常见端口 | 波特率 |
|---|---|---|---|
| 1P 触摸面板（15070） | `touchSerial` | COM3 | 9600 |
| 2P 触摸面板 | `touchSerial2p` | COM4 | 9600 |
| Aime 读卡器（SG-NFC） | `aimeSerial` | COM1 | 115200（`0` = 自动） |
| LED 灯板（BD15070-4） | `ledSerial` / `ledSerial2p` | COM21 / COM23 | 115200 |

## Windows

在设备管理器里把对应设备改成上面表格中的端口号即可。

## Wine（macOS / Linux）

Wine 的 COM 层需要真实 tty，把设备链接进 prefix：

```sh
ln -sf /dev/tty.usbserial-XXXX "$WINEPREFIX/dosdevices/com3"   # 触摸
ln -sf /dev/tty.usbserial-YYYY "$WINEPREFIX/dosdevices/com1"   # 读卡器
```

> Wine 会拒绝 `pty` 对（实测 `IOException: Request not supported`），请使用 CH340 / CP2102 / FTDI 之类的 USB 串口。

## 触摸面板

```toml
[cabinetanywhere]
touchSerial   = "COM3"
touchSerial2p = "COM4"   # 可选
touchBaud     = 9600
```

Mod 先发 `{RSET}` 再发 `{STAT}`，把面板回传的 9 字节 `(…7 bytes…)` 帧解码成 34 区 mask，再通过 `Manager.InputManager.SetNewTouchPanel` 注入游戏。如果 1 秒内没有收到任何帧，就自动回落到键盘触摸，面板掉线不会让触摸直接失效。

## LED 灯板

游戏始终驱动虚拟的 COM21 / COM23：内置虚拟灯板应答 RESET / BOARD_INFO / PROTOCOL_VER / EEPROM 读写，让 SDEZ 完成 LED 初始化并持续产生真实 LED 帧。这些帧会进入 trace 与自定义 DLL；配置了 `ledSerial` / `ledSerial2p` 时，同一批 wire 字节会转发给真实灯板：

```toml
[cabinetanywhere]
ledSerial   = "COM21"
ledSerial2p = "COM23"
ledBaud     = 115200
```

转发是尽力而为的：端口不在只损失灯板，不影响游戏本身的 LED 管线。

LED 帧不打印到控制台，细节只在 `[cabinetanywhere] trace` 里。`led = "off"` 时 Mod 跳过灯板 tap、虚拟灯板与转发。

## Aime 读卡器

```toml
[cabinetanywhere]
aimeSerial = "COM1"
aimeBaud   = 0        # 0 = 自动尝试 115200 / 38400 / 9600
```

空闲时每 20 ms 轮询一次，卡在卡槽上时 100 ms 重新确认；插入检测延迟约 ≤20 ms。

Mod 扮演真 daemon 的 host 侧：

- SG-NFC 帧格式：`0xE0` 同步、`0xD0` 转义、校验和；
- 流程：`GET_FW_VERSION` → `RADIO_ON` → `POLL`；
- FeliCa 卡用 IDm 的十进制形式（私服约定）；
- 经典 Aime 卡走 `MIFARE_SELECT` → `SET_KEY_A` → `AUTHORIZE` → `READ_BLOCK(2)`，取块尾 10 字节 BCD 作为 20 位 Access Code；
- 读卡器 RGB 灯由游戏下发，通过 SG-NFC `0x81`（地址 `0x08`）转发。

读到的卡会通过 `recon_SetAimeCard` 进入 shim，与虚拟卡走同一条路径。

## 常见读卡器

### HINATA / HINATA Lite

有两种接法，本 Mod 都支持。

**官方串口协议**：读卡器是 USB CDC 设备，直接填端口：

```toml
[cabinetanywhere]
aimeSerial = "COM1"   # maimai DX 默认端口，可在设备管理器改成任意可用端口
aimeBaud   = 0
```

HINATA 文档里让 segatools 用户设 `[aime] enable = 0`、以管理员运行，这些在本 Mod 下都不需要（Mod 自己就是 daemon）。

**AimeIO 模式**（`hinata.dll`，AimeIO 固件要求 ≥ 2025052500）：

```toml
[aimeio]
path = hinata.dll
```

把 `hinata.dll` 放到 `Package` 目录（与 `segatools.ini` 同级）即可。实测 64 位公开构建（1.2.2）在 Wine 下报告 AimeIO API **0x0100**，`init` / `poll` 返回 S_OK，无卡时取卡函数返回 S_FALSE，游戏内日志为 `aimeio loaded ... (aimeio api 0x0100 symbols=5/5 v101=no) ... started=yes`，`warnings=0`。

HINATA 文档中 AimeIO 的限制（Amusement IC 无法登录 SEGA 官服、部分非 AIC Banapass 需要 `segatools-banafix`）来自 segatools 的 hook 限制；串口模式走官方读卡器协议，AimeIO 模式的官服行为不在本项目的验证范围内。

### mai_pico / aic_pico 内置读卡器

mai_pico（以及共用 `aic_pico` 模块的手台）额外暴露**第 4 个 USB 串口**作为读卡器：

```toml
[cabinetanywhere]
aimeSerial = "COM5"   # 4 个端口里"不响应 whoami"的那个
aimeBaud   = 0
```

识别端口：向每个端口发 `whoami`，会分别回答 Command Line / Touch / LED；**剩下那个不回答的就是 Aime 端口**。控制器命令行里 `aime mode 0` 对应街机读卡器模式（`mode auto` 也可，固件检测到 115200 的 AiMe 帧会自动选 Aime0）。

### CARDOLLER（evilleaker，已停售）

固件就是 `aic_pico.uf2`，同样有 `AIC Pico CLI Port` 与 `AIC Pico Aime Port`。在 CLI 端口执行 `mode aime0`、`virtual off`，然后把 `aimeSerial` 设为 Aime 端口（`aimeBaud = 0`）。`virtual off` 很重要：开着 Virtual AIC 时 MIFARE 卡会被伪装成 FeliCa，读出的就不是真实 Access Code。

### 其他 aimeio DLL

PC/SC、PN532、手机桥接等只要提供标准 `aimeio.dll`，统一走：

```toml
[aimeio]
path = your_reader.dll
```

版本协商与 segatools 一致：AimeIO 1.0.0 / 1.0.1，未报告版本按 1.0.0 处理，`>= 2.0` 拒绝；只导出 1.0.0 必需符号的 DLL 也能加载。完整兼容性矩阵见[控制器与读卡器兼容性](Reference-Controllers)。
