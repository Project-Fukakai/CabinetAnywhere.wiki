# 按键对照（与 segatools）

本页说明 `Test`、`Service`、`Coin`、`Select` 等输入如何到达游戏，以及与 segatools 的差异。参考实现：segatools 源码里的 `games/mai2io/config.c`、`games/mai2io/mai2io.c`、`games/mai2hook/io4.c`、`mai2io.h`；游戏侧为 `DB/JvsButtonIDEnum.cs`、`IO/Jvs.cs`、`Manager/InputManager.cs`。

## 默认键位完全一致

| 输入 | segatools ini | segatools 默认 | CabinetAnywhere | 说明 |
|---|---|---|---|---|
| Test | `[io4] test` | `VK_F1`（0x70） | 相同键、相同默认值 | Mod 读取 `[io4]` |
| Service | `[io4] service` | `VK_F2`（0x71） | 相同 | |
| Coin | `[io4] coin` | `VK_F3`（0x72） | 相同 | 每次按下投一枚币（上升沿） |
| 1P 环 1..8 | `[button] p1Btn1..8` | `W E D C X Z A Q` | 相同 | |
| 1P Select | `[button] p1Btn9` | `3`（0x33） | 相同 | 第 9 个位置 = Select |
| 2P 环 1..8 | `[button] p2Btn1..8` | `h i f c b a d g` | 相同 | |
| 2P Select | `[button] p2Btn9` | `j`（0x6A） | 相同 | |
| 启用开关 | `[button] enable` | `1` | 相同 | `0` 关闭环键与 Select，保留 Test / Service / Coin |

`[io4]` / `[button]` 的值接受十六进制（`0x70`）、十进制（`112`），以及 CabinetAnywhere 的扩展写法——键名（`F1`、`Enter`）。segatools 自己的 `GetPrivateProfileIntW` 只接受数字。

## 两条路径，同一个终点

```
键盘 ─► KeyBindings（[io4]/[button]） ─┐
                                        ├─► InputRouter.Tick ─► recon_SetSwitch / recon_SetSystemSwitch
[mai2io] DLL ─► mai2_io_get_opbtns ─────┤                       recon_InsertCoin
                 mai2_io_get_gamebtns ──┘        │
                                                  ▼
                                shim InputUnit 值（id："button_01".."select"、"test"、"service"）
                                                  │
                                                  ▼
                    游戏：AMDaemon.Input.Players[i].GetSwitch(id) / Input.System.GetSwitch(id)
                          IO/Jvs.cs JvsSwitch -> Manager.InputManager
```

- **键盘**：Mod 轮询配置的按键，生成 `InputSnapshot`，并按 segatools 的极性应用——环键为低有效（`JvsButtonIDEnum` 里 `button_0x` 的 `invert=1`），Select 与 Test / Service 为高有效（`invert=0`）。Test / Service 进 shim 的 **system** unit（id 为 `test` / `service`）；环键与 Select 进玩家 unit（`button_01`..`button_08` / `select`）。
- **IO DLL**：托管的 `[mai2io]` DLL 提供 `opbtns`（bit 0 test、1 service、2 coin）和每玩家的 9 位 `gamebtns`（bit 0..7 环键、bit 8 Select）。Mod 把它们映射进同一个 snapshot，所以两条路径最终都调用同一组 `recon_*`。DLL 一旦提供帧就完全取代键盘来源，与 segatools 的 `mai2io.dll` 行为一致。
- **Coin** 在 router 里是边沿触发：按住不放的键或 opbtn 位只投一枚币。

## 验证

`dotnet run --project CabinetAnywhere.Tests` 覆盖这一块：

- 默认值与 segatools 一致（`F1/F2/F3`、`3`、`j`），且接受键名与十六进制；
- 极性：环键 `按下 -> wire 0`，Select / Test / Service `按下 -> wire 1`；
- 1P / 2P Select 都发布在 slot 8，wire 值正确；
- `[button] enable=0` 抑制环键与 Select，保留 Test / Service / Coin；
- Coin：每次按下只投一枚，不是每帧一枚，键盘路径与 DLL 路径都一样；
- 用 fake `mai2io.dll` 提供的 `opbtn` / `gamebtn` 会以相同极性、相同边沿行为到达 `recon_SetSwitch` / `SetSystemSwitch` / `InsertCoin`，poll 失败时全部按键释放（fail closed）。

运行时打开 `trace = "trace.jsonl"`（或看控制台）后按键：每次变化会输出一行 `input publish`，带 `p1` / `p2` mask（`bit 8` 为 Select）以及 `test` / `service`；投币会输出 `input coin count=1 total=N`。

## 与 segatools 的差异

- **焦点**：segatools 用 `GetAsyncKeyState` 读键，游戏失焦时也有效；CabinetAnywhere 读 Unity 的按键状态，所以**游戏窗口必须在前台**。这是有意为之：避免全局钩子与 Wine 的输入怪癖。
- **Test / Service 的位置**：segatools 把它们塞进 IO4 板卡的 `buttons[0]`；CabinetAnywhere 把它们作为 daemon 的 **system** InputUnit 开关（`test`、`service`），正是 `IO/Jvs.cs` 通过 `AMDaemon.Input.System.GetSwitch(...)` 读取的位置。游戏可见的结果相同。
- `[touch] p1DebugInput/p2DebugInput`（segatools 的调试输入）不被读取：它只映射额外的调试按键，在真实触摸路径下不需要。
