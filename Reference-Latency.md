# 延迟与性能

结论：游戏内的按键、触摸、读卡器与游戏读取处于同一帧边界，没有额外帧损失；唯一不占游戏帧的额外开销是网络请求的连接建立。

## 帧边界

MelonLoader 的 `OnUpdate` 在 `Main.GameMain.Update` **之后**执行，而游戏是在 `GameMain.Update` 内调用 `InputManager.UpdateTouchPanel()` 和 `InputManager.UpdateAmInput()` 读取触摸与 JVS 的。因此输入 / 触摸 / Aime 的步进入口是 `Main.GameMain.Update` 的 Harmony 前缀（`Patches/GameMainTick.cs`），`OnUpdate` 只作为回退；`CabinetAnywhereMod.StepSeams` 用 `Time.frameCount` 保证一帧只步进一次。

探针记录两处每帧的 `Time.frameCount` 与时间戳，401 帧的结果是：前缀始终先于游戏读取，早 0.1–0.4 ms。该运行环境的帧间隔约 14 ms（60 fps 为 16.7 ms，120 fps 为 8.3 ms）。

## 逐路径对比

| 路径 | segatools 的做法 | 本项目 | 帧 / 时间差 |
|---|---|---|---|
| 按键、Select、Test/Service、投币 | daemon 进程轮询键盘，游戏经 IPC 读 daemon 状态 | 进程内 Host/bridge，`GameMain.Update` 前缀写入 | 同帧；少一次进程间 IPC |
| 键盘触摸（`[touch]` / `[io4]`） | mai2hook 在 daemon 内映射 | 每帧 `TouchBridge.Pump` → `SetNewTouchPanel` | 同帧 |
| 串口 15070 触摸 | 不支持串口触摸 | 后台线程收帧，帧内注入 | ≤ 1 帧 |
| 虚拟 Aime 卡（长按回车 / 卡文件） | daemon 读卡文件 | 每帧扫描按键 → Host 的 Aime 卡注入 | 同帧 |
| `[aimeio]` DLL（HINATA、PC/SC 等） | daemon 每帧 poll DLL | 每帧 `TryPoll` | 同帧 |
| 串口 Aime 读卡器 | 不支持串口读卡 | 空闲 20 ms、卡在 100 ms 轮询 | 插入 ≤ ~20 ms + 一次事务；MIFARE 需 4 次串口往返 |
| LED 灯板 | 真板串口往返 | 进程内虚拟灯板即时 ACK；`ledSerial` 转发 | 不占游戏帧 |
| 网络请求（菜单、成绩上传） | 游戏自带 Mono `HttpWebRequest`（连接池、keep-alive） | 原生 socket 传输，每个请求新建 TCP + TLS、`Connection: close` | 每个请求多 2–3 个 RTT；不占游戏帧 |
| ALL.Net PowerOn | 真 daemon 发 | Mod 发，原始 socket | 仅启动一次 |

## 当前的开销

- **HTTP 连接不复用**：原生传输每个请求重新建连（`Connection: close`）。Windows 上 `[cabinetanywhere] httpTransport = "game"` 使用游戏的 Mono 栈（连接池）；Wine 下 Mono 直连不可用，配置为 `"native"`。
- **串口读卡轮询**：空闲 20 ms、卡在 100 ms，CPU 与串口流量可以忽略。
- **串口触摸**：帧到达后随下一游戏帧注入，最多 1 帧。
- **LED**：虚拟灯板即时应答；`ledSerial` 转发不影响游戏帧。
