# 快速开始

CabinetAnywhere 是**一个 MelonLoader Plugin 文件**：游戏以普通进程启动，Plugin 在启动前接管 AMDaemon。

## 需要准备什么

| 项目 | 说明 |
|---|---|
| **Game Package** | 实测 DX 1.65；原版 `AMDaemon.NET.dll` 必须是可解析的托管程序集 |
| **MelonLoader 0.6.6**（net35） | Plugin 是 net35 程序集 |
| Windows 或 Wine（macOS / Linux） | 实测 Wine 11.20 Staging + DXMT |
|（可选）硬件 | 15070 触摸面板、Arduino 手台、SG-NFC 读卡器 |

运行时不需要 `amdaemon_api.dll` 被替换或删除；Plugin 也不会写入它。

## 1. 构建 Plugin

```sh
dotnet build CabinetAnywhere.sln -c Release
# -> CabinetAnywhere.Plugin/bin/Release/net35/CabinetAnywhere.Plugin.dll
```

构建不需要游戏二进制；NuGet 提供 net35/net46 参考程序集和契约程序集。

## 2. 部署

```text
<game>/Plugins/CabinetAnywhere.Plugin.dll
```

放进游戏根目录的 `Plugins/`，不是 `Sinmai_Data/Plugins/`，也不要放 `Mods/`。

启动时 Plugin：

1. 读取 `Sinmai_Data/Managed/AMDaemon.NET.dll`；
2. 在内存中把 707 个 P/Invoke 方法体改写成 `CabinetAnywhere.Bridge` 调用；
3. 加载被 patch 的原版程序集。

原版 `AMDaemon.NET.dll` 与 `amdaemon_api.dll` 都保持原样。

回退：删除 `Plugins/CabinetAnywhere.Plugin.dll`。

## 3. 配置

把仓库根目录的 `cabinet-anywhere.toml` 复制到 `Sinmai.exe` 同目录：

```toml
[dns]
default = "fawo.170magical.app"

[keychip]
id = "A886-114514191980"

[cabinetanywhere]
powerOn = true
cakeBypass = true
httpTransport = "native"
```

`segatools.ini` 继续有效，`cabinet-anywhere.toml` 覆盖它（TOML > ini > 默认）。完整说明见 [配置](Guide-Config)。

## 4. 启动

双击 `Sinmai.exe`；工作目录必须是游戏包目录。

正常日志：

```text
hooked original AMDaemon.NET: 707 P/Invoke methods -> managed bridge
original AMDaemon.NET hooked in memory (170,496 B, no files written)
-- ready ----------------------------------------------------------------------
  summary cabinetanywhere 0.1.0 up: native=sevens-refraction aquamai=yes jst=yes warnings=0
```

诊断文件：

```text
<game>/Diag/cabinetanywhere-console.log
<game>/Diag/cabinetanywhere-diag.json
```

`summary` 的 `warnings=0` 是正常状态。

## 接下来

- [配置](Guide-Config)
- [串口硬件](Guide-Hardware)
- [示例配置](Guide-Sample-Config)
- [控制器与读卡器兼容性](Reference-Controllers)
- [已知限制](Guide-Limitations)
