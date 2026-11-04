# 与 segatools 的功能对比

| 能力 | segatools | CabinetAnywhere | 状态 |
|---|---|---|---|
| 进程模型 | `inject.exe` + `amdaemon.exe` + `mai2hook.dll` + 游戏 | **单进程**：MelonLoader Plugin + 游戏 | ✅ |
| daemon 实现 | 独立 `amdaemon.exe` | Hook 原版 `AMDaemon.NET.dll`，把 707 个 P/Invoke 方法体改写为托管 bridge 调用 | ✅ |
| ALL.Net PowerOn | 由 daemon 发 | Mod 代发（urlencoded → zlib → base64，原始 socket） | ✅ |
| HTTP 传输 | 游戏自带 `HttpWebRequest` | `httpTransport = "native"` 使用内置 socket 传输；`"game"` 保留 Mono 栈 | ✅ |
| Cake.dll 哈希闸 | 真 daemon 不需要 | `cakeBypass` 绕过静态哈希闸 | ✅ |
| DNS / 服务器 | `[dns] default=` | 同一个键，ini 或 TOML 都可 | ✅ |
| Keychip / netenv | `[keychip]`、`[netenv]` | 兼容 | ✅ |
| VFS 路径 | `[vfs]` | 兼容；不需要 E:/Y: 盘符 | ✅ |
| 键盘输入 | `[io4]` / `[button]` | 相同键位与极性；`keyboard` 开关 | ✅ |
| 键盘触摸 | `[touch]` 映射 | 34 区 mask 注入 `Manager.InputManager.SetNewTouchPanel` | ✅ |
| 串口触摸面板 | 真 daemon 读 COM | 内置 `touchSerial` / `touchSerial2p`，无帧时回退键盘 | ✅ |
| 串口 Aime 读卡器 | 真 daemon 读 COM | 内置 `aimeSerial`（SG-NFC），支持 FeliCa/MIFARE | ✅ |
| 虚拟 Aime 卡 | `[aime] aimePath` 常驻 | 长按 `[aime] scan` 刷卡，松开拔卡 | ✅ |
| 自定义 IO DLL | `[mai2io]` / `[aimeio]` | 相同 ABI 与版本协商 | ✅ |
| LED | `[led15070]` 串口模拟 | 进程内虚拟灯板 + 可选 `ledSerial` 转发 | ✅（真实灯板转发未实测） |
| JST 时钟 | 依赖宿主机 | `forceJst` Harmony 前缀 | ✅ |
| 配置 | `segatools.ini` | `cabinet-anywhere.toml` 主配置 + ini 兼容 | ✅ |
| 诊断 | 无 | Diag JSON、控制台镜像、可选 trace | ✅ |
| 安装 / 卸载 | 手动 | 放入/删除 `Plugins/CabinetAnywhere.Plugin.dll` | ✅ |

不提供 `inject` / daemon 兼容模式，所以不要同时使用 segatools。
