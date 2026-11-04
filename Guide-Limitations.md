# 已知限制

Wine 下已验证：完整启动、联网、键盘 / 触摸 / LED / 读卡器流程。以下部分尚未在真实硬件上验证：

- **LED 灯板转发**：游戏侧的虚拟灯板完成初始化并持续产生 LED 帧，但 `ledSerial` / `ledSerial2p` 向真实 BD15070-4 的转发尚未在硬件上实测；虚拟灯板对 EEPROM 之外的信息只回最小应答。
- **Aime 读卡器灯**：`0x81` RGB 指令有单元测试，缺真实读卡器实测。
- **串口触摸 / Aime 硬件**：协议与状态机有单元测试，真实硬件尚未实测；Wine 下无法用 pty 模拟，需要 USB 串口。
- **自定义 `[mai2io]` / `[aimeio]` DLL**：协议与绑定由模拟后端覆盖；HINATA 公开 DLL 在 Wine 下完成加载与 ABI 协商。
- **平台**：Windows（非 Wine）与非 DXMT 渲染未实测。
- **JVS 板卡**：不提供 `[gfx]` / `[io3]` 这类板卡模拟；输入走 Host 的 input unit。
- **AquaMai 功能级兼容**：启动和模块加载已验证；依赖 AMDaemon bridge 未完整实现 API 的功能需要单独验证。

其他客观限制：

- 原版 `AMDaemon.NET.dll` 必须是可解析的托管程序集；如果发布包加密/加壳，当前 hook 无法读取它。
- Windows `MAX_PATH`（260）约束游戏与 Unity 本身；路径过深时游戏可能失败。
- 控制台非 ASCII 输出需要 UTF-8 终端；日志镜像文件始终是 UTF-8。
- 键盘输入读取 Unity 的按键状态，游戏窗口需要在前台（segatools 用 `GetAsyncKeyState`，不要求焦点）。
- 当前 Plugin 固定使用内存 hook 路径，旧的 `native` / `dllmap` / `replaceNative` 配置不再改变运行方式。
