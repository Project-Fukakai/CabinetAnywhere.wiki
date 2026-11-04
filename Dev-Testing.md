# 构建与测试

## 目录结构

```text
CabinetAnywhere.Core/     配置/编解码/trace
CabinetAnywhere.Mod/      Harmony、IO、网络、串口
CabinetAnywhere.Stubs/    无游戏环境下的 MelonLoader 桩
CabinetAnywhere.Plugin/   单文件 MelonPlugin、Hook、bridge 嵌入
CabinetAnywhere.7sRef/    AMDaemon 类型契约、impl、slim bridge
CabinetAnywhere.Tests/    控制台断言测试
```

## 构建

```sh
dotnet build CabinetAnywhere.sln -c Release
dotnet run --project CabinetAnywhere.Tests -c Release
```

产物：

```text
CabinetAnywhere.Plugin/bin/Release/net35/CabinetAnywhere.Plugin.dll
```

## 门禁

| 门禁 | 命令 | 预期 |
|---|---|---|
| 托管断言 | `dotnet run --project CabinetAnywhere.Tests -c Release` | `PASS 184 / FAIL 0` |
| 全量构建 | `dotnet build CabinetAnywhere.sln -c Release` | 0 error |
| Plugin | 全量构建产物 | 可加载，707 methods hooked |

## 版本与兼容性

- 游戏侧：Unity 2018.4.7f1（Mono net35），实测 DX 1.65；
- 运行时：Windows 或 Wine 11.20 Staging（macOS arm64 实测，DXMT 提供 d3d11/dxgi）；
- Plugin：net35 单程序集，MelonLoader 0.6.6；原版 AMDaemon 只读，patch 仅内存。
