# Unified Logging 与 tracev3 解码

## Unified Logging：系统运行事件的还原

### 9.1 统一日志的组织

Unified Logging 是 Apple 平台的统一日志系统，负责记录系统服务、应用进程、性能事件及运行错误。[^13][^24]

日志以压缩二进制形式保存，需要将事件、格式字符串和运行时间信息组合还原。[^25][^26][^13]

研究归档中的主要结构：

```text
system_logs.logarchive/
├── Info.plist
├── Persist/
│   └── *.tracev3
├── Special/
│   └── *.tracev3
├── Signpost/
│   └── *.tracev3
├── timesync/
│   └── *.timesync
├── 00/ ... FF/
│   └── UUIDText 数据
├── dsc/
└── Extra/
    ├── logdata.statistics.*.jsonl
    ├── logd.*.log
    └── diagnosticd.*.log
```

### 9.2 tracev3 的主要数据结构

`.tracev3` 由多个二进制块组成，主要涉及：[^25][^26]

| 组件 | 作用 |
|---|---|
| Header | 系统及日志头信息 |
| Catalog | 进程、子系统及相关引用信息 |
| ChunkSet | 压缩或封装的事件数据块 |
| Firehose | 日志事件及参数 |
| UUIDText | 日志格式字符串 |
| DSC | Shared Cache 字符串数据 |
| timesync | 连续时间与实际时间对应关系 |

目录 `00` 至 `FF` 主要与 UUIDText 文件的 UUID 路径组织有关。[^25]

### 9.3 时间同步

Unified Logs 中的事件常使用 Mach Continuous Time（Mach 连续时间），需要通过 timesync 数据还原为实际时间。[^25]

其计算可概括为：

$$
T_{\mathrm{wall}}
=
T_{\mathrm{sync}}
+
\left(
T_{\mathrm{event}}-T_{\mathrm{reference}}
\right)
\cdot
\frac{Numerator}{Denominator}
$$

其中 `Numerator` 和 `Denominator` 表示时间基准的转换比例。

### 9.4 日志解码流程

**Unified Logging 解码流程**[^25][^26]

```mermaid
flowchart TD
    A["system_logs.logarchive"] --> B["Info.plist"]
    A --> C["tracev3"]
    A --> D["UUIDText / dsc"]
    A --> E["timesync"]

    C --> F["Chunk Parsing"]
    F --> G["Decompression"]
    G --> H["Firehose Events"]

    D --> I["Format String Resolution"]
    H --> J["Event Reconstruction"]
    I --> J

    E --> K["Timestamp Conversion"]
    J --> L["Structured Log Event"]
    K --> L

    L --> M["JSONL / CSV"]
```

恢复后的统一事件结构建议包含：

```json
{
  "Timestamp": "...",
  "Process": "...",
  "ProcessID": 0,
  "Subsystem": "...",
  "Category": "...",
  "MessageType": "...",
  "EventMessage": "...",
  "SourceTraceV3": "..."
}
```

### 9.5 Windows 上的日志解析

本研究的分析平台为 Windows，核心实现为 C#/.NET 10，使用 Newtonsoft.Json 解析 JSON/JSONL、内置 plist 解析器恢复 XML/Binary plist 以及 NSKeyedArchiver 引用。[^26][^27]

对于 `.tracev3`，可采用跨平台解码器，将完整 `logarchive` 转换为 JSONL 或 CSV，再由 C# 程序进行后续分析。

开源项目 `macos-UnifiedLogs` 提供了跨平台解析实现，并在 2026 年 9 月的版本中加入初步的 iOS 27 支持。[^26]

该解码器提供进程 ID、线程 ID、日志类型、子系统、Category、时间戳及日志消息等字段。[^26]

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^13]: [Viewing Log Messages — Apple Developer Documentation](https://developer.apple.com/documentation/os/viewing-log-messages)
[^24]: [Generating Log Messages from Your Code — Apple Developer Documentation](https://developer.apple.com/documentation/os/generating-log-messages-from-your-code)
[^25]: [Apple Unified Logging and Activity Tracing formats — libyal/dtformats](https://github.com/libyal/dtformats/blob/main/documentation/Apple%20Unified%20Logging%20and%20Activity%20Tracing%20formats.asciidoc)
[^26]: [macos-UnifiedLogs — Mandiant](https://github.com/mandiant/macos-UnifiedLogs)
[^27]: [macos-UnifiedLogs CHANGELOG — Mandiant](https://github.com/mandiant/macos-UnifiedLogs/blob/main/CHANGELOG.md)
