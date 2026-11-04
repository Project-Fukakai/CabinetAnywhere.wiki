# 示例配置

仓库根目录的 `cabinet-anywhere.toml` 是唯一示例：

https://github.com/Project-Fukakai/CabinetAnywhere/blob/main/cabinet-anywhere.toml

把它复制到 `Sinmai.exe` 同目录，按需修改。配置优先级：**TOML > `segatools.ini` > 内置默认**。

最小配置：

```toml
[dns]
default = "aquadx.hydev.org"

[keychip]
id = "A886-114514191980"

[cabinetanywhere]
powerOn = true
cakeBypass = true
httpTransport = "native"
```

首次启动建议只填 `[dns]` 与 `[keychip]`，确认 `summary ... warnings=0` 后再添加串口、`mai2io` / `aimeio` 等硬件配置。
