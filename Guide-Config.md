# 配置

主配置是 `Sinmai.exe` 同目录的 `cabinet-anywhere.toml`（可用 `CABINETANYWHERE_TOML=/path` 指定其他位置）。`segatools.ini` 仍会被读取以兼容 segatools 字段，优先级 **TOML > ini > 内置默认**。

完整带注释的示例：[示例配置](Guide-Sample-Config)。

## 常用开关

```toml
[cabinetanywhere]
appVersion    = 16600     # major*10000 + minor*100 + patch；决定 PowerOn 的 ver 与 AppImage 版本
enabled       = true      # false = Mod 加载但不做任何事
powerOn       = true      # ALL.Net PowerOn
cakeBypass    = true      # 脱壳版 Cake.dll 必开
httpTransport = "native"  # native | game
forceHttps    = false     # 把会话 URI 改写成 https
keyboard      = true
touch         = "auto"    # auto | on | off
led           = "auto"    # off = 完全不接管 LED（不装 tap/虚拟灯板、不转发、不打印帧日志）
aime          = "auto"
native        = "auto"    # auto | native | managed
forceJst      = true
diagnostics   = true
# trace = "trace.jsonl"   # JSONL 启动/原生/IO 追踪
# logHttp = false         # true 时每次网络请求打印一行
# externalIo = true       # 是否托管 [mai2io]/[aimeio] DLL
```

`native = "managed"` 使用托管的 `AMDaemon.NET.dll` 替身，不写 `Sinmai_Data/Plugins/amdaemon_api.dll`；`native = "native"` 保持原有的 dllmap/替换路径；`auto` 在检测到托管替身时优先 managed。

## 串口与灯板

留空表示使用键盘触摸 / 虚拟卡 / 仅虚拟灯板。

```toml
[cabinetanywhere]
touchSerial   = ""        # 例如 "COM3"（1P 触摸面板）
touchSerial2p = ""        # 例如 "COM4"（2P，可选）
touchBaud     = 9600
aimeSerial    = ""        # 例如 "COM1"（SG-NFC 读卡器 / mai_pico 第 4 个串口）
aimeBaud      = 115200    # 0 = 自动尝试 115200/38400/9600（USB CDC 类设备无意义）
ledSerial     = ""        # 例如 "COM21"
ledSerial2p   = ""        # 例如 "COM23"
ledBaud       = 115200
```

接线方式见[串口硬件](Guide-Hardware)。

## 服务器与 Keychip

```toml
[dns]
default = "aquadx.hydev.org"   # 服务器域名或 IP

[keychip]
id      = "A886-114514191980"
region  = 1                    # SDEZ = 1
subnet  = "192.168.1.0/24"     # 可选：网络属性来源

[netenv]
# 与 segatools 的 [netenv] 相同；未填时由 keychip subnet 推导
```

`[dns]`、`[keychip]`、`[netenv]`、`[vfs]`、`[system]`、`[io4]`、`[button]`、`[aime]`、`[mai2io]`、`[aimeio]` 这些段落名与 segatools 保持一致，可以直接复用现有 ini 内容。

## 键盘与虚拟卡

```toml
[aime]
scan = "Enter"            # 长按该键刷卡，松开拔卡；设为 "" 可关闭键盘刷卡

[mai2io]                  # 可选：第三方 IO DLL
#path = "mai2io.dll"

[aimeio]                  # 可选：第三方读卡器 DLL（如 HINATA）
#path = "hinata.dll"
```

键位、极性与 test/service/coin 的行为见[按键对照](Reference-Keys)。

## 环境变量

环境变量优先于 TOML 与 ini：

| 变量 | 作用 |
|---|---|
| `CABINETANYWHERE_TOML` | 指定 TOML 路径 |
| `CABINETANYWHERE_INI` | 指定 ini 路径 |
| `CABINETANYWHERE_TRACE` | JSONL trace 路径 |
| `CABINETANYWHERE_LOG_HTTP` | `1` 打印 HTTP 请求 |
| `CABINETANYWHERE_CONSOLE_MODE` | 控制台输出模式 |
| `CABINETANYWHERE_DISABLE` | `1` 完全禁用 Mod |
| `CABINETANYWHERE_TOUCH_SERIAL` / `_2P` | 触摸串口覆盖 |
| `CABINETANYWHERE_AIME_SERIAL` | 读卡器串口覆盖 |
| `CABINETANYWHERE_LED_SERIAL` / `_2P` | 灯板串口覆盖 |

环境变量仍沿用历史 `AMDSHIM_*` 名称 —— 那是内部契约，不是面向用户的配置面。

## 自定义 IO DLL 的输出

托管的 `[mai2io]` / `[aimeio]` DLL 写往 **stdout / stderr** 的内容会被捕获，并以 `dll:` 前缀输出到控制台与 `Diag/cabinetanywhere-console.log`：

```
  dll         adx-mai2io: io4 server connected
  dll         adx-mai2io: poll ok
```

捕获在 `LoadLibrary` 之前安装（重定向标准句柄并把 `msvcrt` / `ucrtbase` 的 fd 1/2 一起改写），`printf` / `fprintf` 也会被捕获；DLL 需自行 flush。原生 DLL 的 `OutputDebugString` 输出不在捕获范围内。

## 与 segatools.ini 的关系

- `[dns]`、`[keychip]`、`[netenv]`、`[vfs]`、`[button]`、`[io4]`、`[aime]`、`[mai2io]`、`[aimeio]` 直接兼容；
- `[vfs] amfs`（ICF1/ICF2）**无需安装**，可留空或不配置；`.pack` 同样不需要；
- `[vfd]`、`[pcbid]`、`[io4]` 的硬件位、`[system]` 等无对应硬件的段落会被读取后忽略；
- 没有 `inject` / daemon 兼容模式，所以**不要同时使用 segatools**。
