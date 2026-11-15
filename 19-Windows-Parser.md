# Windows C# / .NET 10 解析器

## Windows 自动化诊断系统设计

### 10.1 设计目标

研究者计划采用 C# 与 .NET 10，在 Windows 中实现完全本地化的 sysdiagnose 解析器，并将分析能力集成到 WinForms 界面。[^28]

系统采用分层架构：

```text
Diagnostic API
    ↓
Archive Scanner
    ↓
Format Detection
    ↓
Plist / JSON / Text / Trace Decoder
    ↓
Raw Field Extraction
    ↓
Eligibility / Region / Model / Log Analysis
    ↓
Evidence Correlation
    ↓
Diagnostic Report
```

### 10.2 主要分析模块

**程序组件**

| 类 | 主要职责 |
|---|---|
| `ArchiveWalker` | ZIP、TAR、目录及嵌套归档遍历 |
| `DiagnosticScanner` | 文件识别与扫描调度 |
| `ApplePlistReader` | plist 入口解析 |
| `BinaryPlistReader` | Binary plist 对象表解析 |
| `KeyedArchiveDecoder` | NSKeyedArchiver 对象还原 |
| `FieldTreeWalker` | 字段路径递归展开 |
| `EligibilityAnalyzer` | 资格域与 Policy 分析 |
| `CountryEstimateAnalyzer` | 国家估计对象提取 |
| `RegionAnalyzer` | 地区及网络地区信号 |
| `GenerativeAvailabilityAnalyzer` | GEAvailability 分析 |
| `ModelCatalogAnalyzer` | 模型目录及管理信息 |
| `NetworkEvidenceAnalyzer` | 网络证据提取 |
| `LogArchiveInspector` | 日志归档结构识别 |
| `LogEvidenceAnalyzer` | 日志错误与功能事件识别 |
| `FeatureCorrelator` | 多源功能证据关联 |
| `ReportExporter` | JSON、JSONL、Markdown 输出 |
| `DiagnosticApi` | 对外统一接口 |

研究使用的源代码原型按 7 组组织，合计 28 个 `.cs`，所有 JSON 处理统一使用 `Newtonsoft.Json`。程序集与输出路径在用户自行创建的 WinForms 项目中配置。[^29]

### 10.3 全量扫描

统一扫描入口为：

```csharp
DiagnosticReport report =
    await DiagnosticApi.AnalyzeManyAsync(
        inputs,
        outputDirectory,
        options,
        progress,
        cancellationToken);
```

该入口负责调用已注册的扫描与分析组件。

主要输出文件：

| 文件 | 内容 |
|---|---|
| `report.json` | 总体分析结果 |
| `report.md` | 可阅读的诊断报告 |
| `plist_fields.jsonl` | 已提取的 plist / JSON 字段 |
| `eligibility_domains.jsonl` | 资格域 |
| `ge_usecases.jsonl` | 功能用例 |
| `regions.jsonl` | 国家地区证据 |
| `models.jsonl` | 模型资源 |
| `evidence.jsonl` | 功能状态及错误证据 |
| `path_hits.jsonl` | 命中的文件路径规则 |
| `warnings.jsonl` | 解析异常及警告 |

### 10.4 字段索引与自定义扩展

对于任意原始字段，建议保存：[^29]

```json
{
  "SourceFile": "logs/OSEligibility/state.plist",
  "Format": "XML_PLIST",
  "FieldPath": "OS_ELIGIBILITY_STATE_DUMP_INPUTS.OS_ELIGIBILITY_INPUT_COUNTRY_LOCATION",
  "Key": "OS_ELIGIBILITY_INPUT_COUNTRY_LOCATION",
  "ValueType": "string",
  "RawValue": "...",
  "DecodedValue": "...",
  "TimestampUTC": null,
  "ByteOffset": null,
  "Parser": "EligibilityInputParser"
}
```

字段映射和分析规则分别维护。

例如：

```text
原始字段
    ↓
FieldPath 索引
    ↓
字段解码与规范化
    ↓
Domain / Use Case 关联
    ↓
诊断状态
    ↓
WinForms 显示
```

这样可以根据新系统出现的字段扩展分析规则，并保留原始资料以供重新分析。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^28]: [Windows Forms Overview — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview/)
[^29]: [Serializing and Deserializing JSON — Json.NET Documentation](https://www.newtonsoft.com/json/help/html/SerializingJSON.htm)
