# 快速开始

CabinetAnywhere 是**一个 MelonLoader Plugin 文件**：游戏以普通进程启动，Plugin 在启动前接管 AMDaemon。

## 需要准备什么

| 项目 | 说明 |
|---|---|
| **Game Package** | 实测 **DX 1.65**；`Assembly-CSharp` 等必要二进制已脱壳（与 segatools + AquaMai 的要求相同） |
| **MelonLoader 0.6.6**（net35） | Plugin 是 `net35` 程序集；Unity 2018.4 没有 `netstandard` 门面 |
| Windows 或 Wine（macOS / Linux） | 实测 macOS arm64 + Wine 11.20 Staging + DXMT；Windows 理论可用 |
|（可选）硬件 | 15070 触摸面板、Arduino 手台、SG-NFC 读卡器。不需要管理员权限 |

## 1. 构建 Plugin

```sh
dotnet build CabinetAnywhere.sln -c Release
# -> CabinetAnywhere.Plugin/bin/Release/net35/CabinetAnywhere.Plugin.dll
```

不需要游戏二进制，也不需要预先安装 .NET Framework；NuGet 会提供 net35/net46 参考程序集和契约程序集。

## 2. 部署

把生成的 `CabinetAnywhere.Plugin.dll` 放进游戏根目录的 `Plugins/`（不是 `Sinmai_Data/Plugins/`，也不要放 `Mods/`）：

```text
<game>/Plugins/CabinetAnywhere.Plugin.dll
```

启动时 Plugin 读取原版 `Sinmai_Data/Managed/AMDaemon.NET.dll`，在内存中把 707 个 P/Invoke 方法体改写成托管 bridge 调用，然后加载被 patch 的原版程序集。**不替换、不删除、不写入游戏文件**；SEGA 的 `amdaemon_api.dll` 和原版 `AMDaemon.NET.dll` 都保持原样。

启动日志出现 `hooked original AMDaemon.NET: 707 P/Invoke methods` 和 `native=sevens-refraction` 表示生效。

回退：删除 `Plugins/CabinetAnywhere.Plugin.dll` 即可。

## 3. 配置

把仓库根目录的 `cabinet-anywhere.toml` 复制到 `Sinmai.exe` 同目录，至少填服务器与 Keychip：

```toml
[dns]
default = "fawo.170magical.app"

[keychip]
id = "A886-114514191980"

[cabinetanywhere]
powerOn       = true
cakeBypass    = true
httpTransport = "native"
```

`segatools.ini` 继续有效，`cabinet-anywhere.toml` 覆盖它（优先级 **TOML > ini > 内置默认**）。完整键位说明见 [配置](Guide-Config)。

## 4. 启动

双击 `Sinmai.exe` 即可；没有要注入的东西，也没有 daemon 要启动。要求**工作目录为游戏包目录**。

正常启动的日志大致如下：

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

判断是否正常：`summary` 行 `warnings=0`。

## 接下来

- [配置](Guide-Config)：TOML / ini / 环境变量的完整说明
- [串口硬件](Guide-Hardware)：触摸面板、LED 灯板、Aime 读卡器怎么接
- [示例配置](Guide-Sample-Config)
- [控制器与读卡器兼容性](Reference-Controllers)
- [已知限制](Guide-Limitations)
