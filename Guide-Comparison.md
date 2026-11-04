# 与 segatools 的功能对比

| 能力 | segatools | CabinetAnywhere | 状态 |
|---|---|---|---|
| 进程模型 | `inject.exe` + `amdaemon.exe` + `mai2hook.dll` + 游戏 | **单进程**：MelonLoader Mod + 原生 `amdaemon_api` shim | ✅ |
| daemon ABI | 真 `amdaemon.exe` | 713 个 ABI 导出 + 12 个 `recon_*`（按键 / 投币 / 刷卡 / 路径 / trace / Aime 灯）+ 1 个辅助 | ✅ |
| ALL.Net PowerOn | 由 daemon 发 | Mod 代发（urlencoded → zlib → base64，原始 socket），并把会话 URI 交给游戏 | ✅ |
| HTTP 传输 | 游戏自带 `HttpWebRequest` | Windows 下可用；Wine 下 Mono 直连打不开，Mod 提供**原生 socket 传输**，复用游戏自己的 `CipherAES` / zlib（`httpTransport = "native"`） | ✅ |
| Cake.dll 哈希闸 | 不需要（真 daemon） | 绕过（`cakeBypass`）—— 用脱壳版时必须开 | ✅ |
| DNS / 服务器 | `[dns] default=` | 同一个键，ini 或 toml 都可 | ✅ |
| Keychip / netenv | `[keychip]`、`[netenv]` | 相同 | ✅ |
| VFS 路径 | `[vfs]` | 相同（E:/Y: 不是硬编码的路径，见[安装路径兼容](Reference-Paths)） | ✅ |
| 键盘输入 | `[io4]`、`[button]` 键位 | 相同键位（支持名字或十六进制；极性、test / service / coin 对齐，见[按键对照](Reference-Keys)） | ✅ |
| 键盘触摸 | `[touch]` 映射进 daemon | `[io4]` 按键 → 34 区 mask → 游戏的 `Manager.InputManager.SetNewTouchPanel` 注入点；开关 `[cabinetanywhere] touch` | ✅ |
| **串口触摸面板** | 真 daemon 读 COM3/COM4 | **内置**：`touchSerial` / `touchSerial2p` 打开面板串口（`{RSET}` / `{STAT}` + 9 字节帧），解码后走同一条注入点；无帧 1 秒自动回落键盘 | ✅ |
| **串口 Aime 读卡器** | 真 daemon 读 COM1 | **内置**：`aimeSerial` 扮演 daemon 的 host 侧（SG-NFC：`0xE0` 同步 / `0xD0` 转义 / 校验和；FeliCa IDm → 20 位十进制，MIFARE 走 SELECT / SET_KEY / AUTHORIZE / READ_BLOCK(2) 取 LUID；读卡器 RGB 灯随游戏状态下发 `0x81`）；`aimeBaud = 0` 自动探测 115200 / 38400 / 9600 | ✅ |
| 虚拟 Aime 卡 | `[aime] aimePath` 文件，卡常驻 | **长按回车刷卡**，松开拔卡（也支持 `aimePath` / `MAI_AIME_CARD`） | ✅ |
| 自定义 IO DLL | `[mai2io] path=`、`[aimeio] path=` | 相同路径、相同版本协商（mai2io 1.0.1 / 1.0.2、aimeio 1.0.0 / 1.0.1），失败自动回退内置实现 | ✅ |
| 控制器兼容 | 取决于生态 | 键盘类直接可用；`mai2io` / `aimeio` 直接托管；串口类走串口桥——详见[控制器与读卡器兼容性](Reference-Controllers) | ✅ |
| LED（15070） | `[led15070]` 串口板卡模拟 | **虚拟灯板**接管 COM21 / COM23：应答 RESET / BOARD_INFO / PROTOCOL_VER / EEPROM 读写，让游戏跑完初始化并持续输出 LED 帧 → `LedBridge` → trace / 自定义 DLL；`ledSerial` / `ledSerial2p` 把同一批帧转发给真实灯板 | ✅（真实灯板转发未实测） |
| JST 时钟 | 依赖宿主机时钟 | `forceJst` 让游戏以为自己运行在 JST | ✅ |
| 配置文件 | `segatools.ini` | **`cabinet-anywhere.toml`**（主配置）+ `segatools.ini`（兼容），优先级 TOML > ini | ✅ |
| 诊断 | 无 | `Diag/cabinetanywhere-diag.json`、控制台镜像、可选 JSONL trace、启动横幅、自检界面底部 `CabinetAnywhere vX.Y.Z` | ✅ |
| 安装 / 卸载 | 手动 | 放入/删除 `Plugins/CabinetAnywhere.Plugin.dll` | ✅ |

其余 segatools 段落（`[vfd]`、`[pcbid]`、`[io4]` 硬件位、`[system]`）会被读取并在没有对应硬件时忽略；本项目不提供 `inject` / daemon 兼容模式，所以不要同时使用 segatools。
