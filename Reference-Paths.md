# 安装路径与盘符兼容性

segatools 的 README 要求游戏路径不要放在 `E:\` 或 `Y:\`，且路径中不能有空格、非 ASCII 字符或特殊符号。本页说明这些限制从哪来、CabinetAnywhere 去掉了哪些，以及验证依据。

## 1. segatools 为什么保留 E:\ 和 Y:\

segatools 安装了一个注册表 / VFS 钩子，会改写 daemon 的两个路径根（`common/platform/vfs.c`）：

```c
static HRESULT vfs_reg_read_amfs(void *bytes, uint32_t *nbytes)
{
    return reg_hook_read_wstr(bytes, nbytes, L"E:\\");   /* AMFS / ICF 挂载点 */
}

static HRESULT vfs_reg_read_appdata(void *bytes, uint32_t *nbytes)
{
    return reg_hook_read_wstr(bytes, nbytes, L"Y:\\");   /* 存档（appdata）根 */
}
```

`E:\` 成为 AMFS 挂载点，`Y:\` 成为存档根，所以装在两个盘符下的游戏会与钩子共享命名空间——这就是那条警告的来历。为 segatools 准备的 Wine prefix 甚至会直接带上这些映射，例如本项目的环境中 `dosdevices/` 包含：

```
d: -> /Volumes/AkariMo/SDEZ_pkg          （游戏）
e: -> /private/tmp/refs/a005mnt          （E:\ = AMFS）
y: -> /Volumes/AkariMo/SDEZ_pkg/AppData  （Y:\ = 存档）
```

警告的另一半来自按 ANSI 处理路径的 C 代码：窄字符 `fopen()` / `_mkdir()`、`wcstombs()`、固定大小的 `MAX_PATH` 缓冲区，以及 `inject.exe` 的命令行必须引用游戏路径。上述任何一处都会让空格、中文或 `&` / `#` 变成故障点。

## 2. CabinetAnywhere 去掉了什么

| 限制 | segatools | CabinetAnywhere |
|---|---|---|
| 游戏位于 `E:\` / `Y:\` | 与 AMFS / 存档挂载冲突 | **不保留这两个盘符**——没有注册表钩子，也不挂盘 |
| 盘符本身 | `E:\` / `Y:\` 隐式存在，`Y:\` 还用于 appdata | 路径来自 `[vfs] amfs/option/appdata`（未设置时完全不改写） |
| 路径中的空格 | `inject.exe` 命令行、`MAX_PATH` 的 C 缓冲区 | **没有命令行**（直接启动 `Sinmai.exe`）；托管字符串 |
| 中文 / 非 ASCII | 窄字符 C API（`fopen`、`wcstombs`） | 托管 Unicode（TOML / ini 为 UTF-8）+ 持久化使用 **UTF-16 shim 入口** |
| 特殊字符（`&`、`#`） | 命令行引用 | 不经过命令行传递 |

具体来说：

- **没有注入器**：没有任何东西把安装路径拼进命令行；Mod 由 MelonLoader 在进程内加载，shim 是游戏 P/Invoke 的 DLL。
- **没有注册表 / VFS 钩子**：只有在配置了 `[vfs] amfs` / `[vfs] appdata` 时，`VfsPathMapper` 才会映射 `E:` / `Y:`，而且映射到你指定的目录。`[vfs]` 为空时完全不改写路径，所以装在 `E:\` 或 `Y:\` 的游戏与其他位置表现一致。
- **ICF 无需安装**：`ICF1` / `ICF2` 不是必需文件，`[vfs] amfs` 可留空；版本与联网由 `appVersion` 和 Mod 的 PowerOn 提供。
- **Unicode 持久化**：`recon_SetBackupDirW` / `recon_SetTraceW` 使用 UTF-16，转成 UTF-8 后调用 `_wfopen()` / `_wmkdir()`；Mod 优先使用宽字符入口，缺失时回退 ANSI 符号。因此 `D:\Package\Diag\日志 备份` 这样的路径可以正常工作。
- **部署**：只需把 `CabinetAnywhere.Plugin.dll` 放入 `Plugins/`，没有安装脚本。

## 3. 验证依据

- 游戏内：在 `segatools.ini` 里设置 `[cabinetanywhere] backup = Diag/日志 备份`，下次启动时目录出现且包含真实记录（`amdshim_record_00.bin` …），说明 shim 正确写入了 UTF-8 / UTF-16 路径，启动摘要保持 `warnings=0`。
- shim 探针（同一 Wine prefix 下的 mingw 程序）：`recon_SetBackupDirW(L"D:\probe\探针 目录")` 创建了带中文和空格的目录，`recon_SetTraceW` 也在其中写出了 trace 文件。
- 在含空格/中文的路径下直接放置/删除 Plugin：干净回退。

## 4. 仍然存在的限制

- Windows 的 `MAX_PATH`（260）依然约束游戏与 Unity 本身。shim 自己的缓冲区是 512 / 1024 字节，不是瓶颈，但路径过深时游戏可能失败。
- 带空格 / 中文的路径下**完整安装的游戏**没有做过端到端验证：包体 66 GB，而符号链接的方式行不通（Unity 会在可执行文件旁解析 `Sinmai_Data`，符号链接无法提供）。各组件是分别验证的。
- 如果 `cabinet-anywhere.toml` / `segatools.ini` 中含非 ASCII 路径，请保存为 **UTF-8**。
- 控制台输出非 ASCII 字符需要 UTF-8 终端；Mod 写出 UTF-8 字节，日志镜像文件始终是 UTF-8。
