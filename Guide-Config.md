# 配置

主配置是 `Sinmai.exe` 同目录的 `cabinet-anywhere.toml`，可用 `CABINETANYWHERE_TOML` 指定其他位置。`segatools.ini` 仍会被读取，优先级 **TOML > ini > 内置默认**。

完整示例见仓库根目录的 [cabinet-anywhere.toml](https://github.com/Project-Fukakai/CabinetAnywhere/blob/main/cabinet-anywhere.toml)。

## 常用开关

```toml
[cabinetanywhere]
enabled       = true      # false = 加载但不执行
powerOn       = true
cakeBypass    = true
httpTransport = "native"  # native | game
forceHttps    = false
keyboard      = true
touch         = "auto"    # auto | on | off
led           = "auto"    # auto | on | off
aime          = "auto"    # auto | on | off
forceJst      = true
diagnostics   = true
# trace = "trace.jsonl"
# logHttp = false
# externalIo = true
```

旧的 `[cabinetanywhere] native` / `dllmap` / `replaceNative` 字段只保留解析兼容，不参与当前 Plugin 的运行时路径；当前固定使用内存中的原版 AMDaemon hook。

## 串口与灯板

```toml
[cabinetanywhere]
touchSerial   = ""
touchSerial2p = ""
touchBaud     = 9600
aimeSerial    = ""
aimeBaud      = 115200
ledSerial     = ""
ledSerial2p   = ""
ledBaud       = 115200
```

留空表示键盘触摸 / 虚拟卡 / 仅虚拟灯板。接线见 [串口硬件](Guide-Hardware)。

## 服务器与 Keychip

```toml
[dns]
default = "aquadx.hydev.org"

[keychip]
id     = "A886-114514191980"
region = 1

[netenv]
subnet = "10.7.129.0"
```

`[dns]`、`[keychip]`、`[netenv]`、`[vfs]`、`[system]`、`[io4]`、`[button]`、`[aime]`、`[mai2io]`、`[aimeio]` 与 segatools 兼容。

## 键盘与虚拟卡

```toml
[aime]
scan = "Enter"      # 长按刷卡，松开拔卡；"" 关闭

[mai2io]
#path = "mai2io.dll"

[aimeio]
#path = "hinata.dll"
```

键位与极性见 [按键对照](Reference-Keys)。

## 环境变量

| 变量 | 作用 |
|---|---|
| `CABINETANYWHERE_TOML` | TOML 路径 |
| `CABINETANYWHERE_INI` | ini 路径 |
| `CABINETANYWHERE_TRACE` | trace 路径 |
| `CABINETANYWHERE_LOG_HTTP` | `1` 打印 HTTP 请求 |
| `CABINETANYWHERE_DISABLE` | `1` 完全禁用 |
| `CABINETANYWHERE_TOUCH_SERIAL` / `_2P` | 触摸串口覆盖 |
| `CABINETANYWHERE_AIME_SERIAL` | 读卡器串口覆盖 |
| `CABINETANYWHERE_LED_SERIAL` / `_2P` | 灯板串口覆盖 |

## 自定义 IO DLL 输出

`[mai2io]` / `[aimeio]` DLL 的 stdout/stderr 会以 `dll:` 前缀写入控制台和 `Diag/cabinetanywhere-console.log`。

## 与 segatools.ini 的关系

- 直接兼容 `[dns]`、`[keychip]`、`[netenv]`、`[vfs]`、`[button]`、`[io4]`、`[aime]`、`[mai2io]`、`[aimeio]`；
- `[vfs] amfs` / ICF 不是必需；
- `[vfd]`、`[pcbid]`、`[system]` 等无对应硬件的段落会被读取后忽略；
- 不要同时使用 segatools。
