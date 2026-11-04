# CabinetAnywhere

**一个 MelonLoader Plugin，取代 segatools。**

CabinetAnywhere 在游戏启动前读取原版 `AMDaemon.NET.dll`，用 Cecil 把 707 个 P/Invoke 方法体改写成托管 bridge 调用，再从内存加载被 patch 的原版程序集；不替换、不删除、不写入游戏文件。

## 文档

- [快速开始](Guide-Start)
- [与 segatools 对比](Guide-Comparison)
- [配置](Guide-Config)
- [串口硬件](Guide-Hardware)
- [示例配置](Guide-Sample-Config)
- [控制器与读卡器兼容性](Reference-Controllers)
- [按键对照](Reference-Keys)
- [安装路径兼容](Reference-Paths)
- [延迟与性能](Reference-Latency)
- [架构总览](Dev-Overview)
- [构建与测试](Dev-Testing)
- [已知限制](Guide-Limitations)
