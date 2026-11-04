# 安装路径与盘符兼容性

segatools 的 README 要求游戏路径不要放在 `E:\` 或 `Y:\`，且路径不能包含空格、非 ASCII 字符或特殊符号。当前 CabinetAnywhere 不再依赖旧原生 shim 的路径缓冲区，主要限制来自游戏与 Unity 本身。

## 当前行为

| 路径问题 | 当前实现 |
|---|---|
| 盘符 `E:` / `Y:` | 不再硬编码；Plugin 使用 `AppDomain.CurrentDomain.BaseDirectory` 和相对路径 |
| 注入器拼接命令行 | 没有注入器；MelonLoader 在进程内加载 Plugin |
| 原版 `AMDaemon.NET` | 通过绝对路径读取 `Sinmai_Data/Managed/AMDaemon.NET.dll`，只读 |
| 日志 / trace / Diag | 由托管代码写 UTF-8，路径来自配置或游戏根目录 |
| TOML / ini | UTF-8；支持中文和空格路径 |
| Windows `MAX_PATH` | 游戏 / Unity 本身仍受 260 字符限制 |

## 当前的硬约束

- 原版 `AMDaemon.NET.dll` 必须能由 Mono.Cecil 读取；
- 运行工作目录必须是游戏包目录；
- `Sinmai_Data` 必须与 `Sinmai.exe` 在常规相对位置；
- 日志与 trace 目录需要可写；
- 路径过深仍可能触发游戏/Unity 的 `MAX_PATH` 问题。

## 部署验证

在含空格 / 中文的路径下：

1. 放入 `Plugins/CabinetAnywhere.Plugin.dll`；
2. 复制 `cabinet-anywhere.toml` 到 `Sinmai.exe` 旁边；
3. 启动后检查：

```text
Diag/cabinetanywhere-console.log
Diag/cabinetanywhere-diag.json
```

`summary ... warnings=0` 表示配置与路径解析正常。

删除 Plugin 即可回退，不依赖安装器或备份文件。

## 仍然存在的限制

- 带空格 / 中文的完整 66 GB 游戏包没有做端到端验证（各组件分别验证）；
- 如果游戏或 Unity 自身不支持的字符/长度，CabinetAnywhere 无法绕过；
- 配置文件和日志建议统一使用 UTF-8。
