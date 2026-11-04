# 架构总览

CabinetAnywhere 由 Plugin 与 Build-time AMDaemon 契约组成。

| 部分 | 语言 | 产物 | 位置 |
|---|---|---|---|
| 单文件 Plugin | C# / net35 | `Plugins/CabinetAnywhere.Plugin.dll` | `CabinetAnywhere.Plugin/` |
| AMDaemon 契约 | C# / net46 | 构建期 `AMDaemon.NET`（不发布） | `CabinetAnywhere.7sRef/` |
| 托管 bridge | C# / net46 | 内嵌在 Plugin 中 | `CabinetAnywhere.7sRef/bridge/` |

## 运行时形态

```text
Sinmai.exe
├─ version.dll                         MelonLoader 0.6.x
├─ Plugins/CabinetAnywhere.Plugin.dll
│   ├─ 读取 Sinmai_Data/Managed/AMDaemon.NET.dll
│   ├─ Cecil 改写 707 个 P/Invoke 方法体 -> CabinetAnywhere.Bridge
│   └─ Assembly.Load(patched original)
├─ Sinmai_Data/Plugins/amdaemon_api.dll   SEGA 原文件，保持原样
├─ Mods/AquaMai.dll                       保持原样
├─ cabinet-anywhere.toml                  主配置（可选）
└─ segatools.ini                          仍会读取；TOML 优先
```

原版 `AMDaemon.NET.dll` 只读；patched 版本仅存在于内存。

## 启动顺序

`MelonPlugin.OnPreInitialization`：

1. 读取原版 `AMDaemon.NET.dll`；
2. 加载内嵌的 `CabinetAnywhere.Bridge`；
3. 用 Cecil 把 707 个 `IsPInvokeImpl` 方法改写成 `CabinetAnywhere.Bridge.BridgeApi` 调用；
4. `Assembly.Load(patched bytes)`，Mono 后续绑定这个实例。

`OnApplicationStarted` 调用共享 `CabinetAnywhere.Mod.Host.Start`：

1. 读取配置（TOML > ini > 默认值）；
2. 发布 `AMDSHIM_*` 环境变量；
3. ALL.Net PowerOn；
4. 安装补丁：Cake 哈希闸、HTTP 传输、LED、触摸注入点；
5. 构建 IO/Aime 层，输出 `ready` 摘要。

## 构建期契约

`CabinetAnywhere.7sRef/api/AMDaemon.Types.cs` 只有类型和签名。Contract 项目把它和 `impl/` 编译为名为 `AMDaemon.NET` 的构建期程序集，供 bridge 编译；该程序集不随插件发布。运行时 bridge 引用解析到游戏自己的原版程序集。

## 继续阅读

- [构建与测试](Dev-Testing)
