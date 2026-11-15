# Jetsam、崩溃及内存资源异常

### 8.4 Jetsam 与内存资源异常

Jetsam 是 iOS 内存压力及进程资源管理机制的重要部分。[^14][^23]

典型文件：

```text
cr/JetsamEvent-*.ips
cr/me/*.lite_diag
```

JetsamEvent 包含进程状态、资源页数、内存状态及终止原因等数据。

Memory Resource Exception 文件则可包含：

```text
MRE_PID
MRE_PPID
MRE_ExecName
MRE_ExecPath
MRE_ExceptionType
MRE_LimitValue
MRE_LedgerPhysFootprint
MRE_LedgerPhysFootprintPeak
MRE_ExecutionStack
```

研究过程中，在 `./cr/me/*.lite_diag` 以及单独收集的 `agentstored` 内存资源异常中发现 `per-process-limit` 类型的终止记录，可通过 `MemoryResourceExceptionMetaData.MRE_ExceptionType` 与 `MRE_ExecName` 定位。对应 JetsamEvent 中记录的驻留内存约为 9.48 MiB。

该类事件可用于研究 Siri 相关后台服务的资源限制、进程生命周期及运行稳定性。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^14]: [Identifying high-memory use with jetsam event reports — Apple Developer Documentation](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports)
[^23]: [Diagnosing issues using crash reports and device logs — Apple Developer Documentation](https://developer.apple.com/documentation/xcode/diagnosing-issues-using-crash-reports-and-device-logs)
