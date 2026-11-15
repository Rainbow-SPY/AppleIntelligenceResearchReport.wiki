# sysdiagnose 目录与文件索引

## sysdiagnose 数据集与文件组织结构

### 2.1 样本统计

以解压后的 sysdiagnose 根目录 `./` 为统计范围，递归枚举所有非目录文件，按第一级子目录归类，得到以下结果。

**核心 sysdiagnose 归档统计**

| 目录 | 文件数 | 主要内容 |
|---|---:|---|
| `system_logs.logarchive/` | 1,021 | 统一日志、字符串表、时间同步、统计文件 |
| `logs/` | 109 | 系统资格、国家估计、模型目录、资源配置 |
| `cr/` | 6 | Jetsam 和内存资源异常 |
| **总计** | **1,136** | 核心诊断资料 |

该归档包含 **66 个 `.tracev3` 文件**和 **1 个 `.timesync` 文件**。日志归档与其他系统状态快照共同构成此次研究的主要证据来源。

### 2.2 目录组织

```text
sysdiagnose/
│
├── logs/
│   ├── OSEligibility/
│   ├── Country/
│   ├── GenerativeExperiences/
│   ├── ModelCatalog/
│   ├── ModelManager/
│   ├── UnifiedAsset/
│   ├── MobileAsset/
│   ├── Trial/
│   └── DeviceConfiguration/
│
├── system_logs.logarchive/
│   ├── Info.plist
│   ├── Persist/
│   ├── Special/
│   ├── Signpost/
│   ├── timesync/
│   ├── dsc/
│   ├── Extra/
│   └── 00/ ... FF/
│
└── cr/
    ├── JetsamEvent-*.ips
    └── me/
        └── *.lite_diag
```

补充采集的网络及服务诊断中，还包含 `./logs/Networking/`、`./summaries/` 与 `./crashes_and_spins/` 等位置，供网络、Siri 和异常分析使用。

Apple 的诊断文档将 sysdiagnose 用于收集系统状态、崩溃与近期日志；本研究从归档中的 `system_logs.logarchive` 提取运行证据。[^6][^7]

### 2.3 核心诊断文件与编码格式

**核心数据文件、用途和编码格式**

| 相对路径 | 研究内容 | 数据格式 |
|---|---|---|
| `logs/OSEligibility/state.plist` | 资格输入、Policy、资格答案 | XML plist |
| `logs/Country/countryCodeCache.plist` | 国家估计、位置来源 | Binary plist / NSKeyedArchiver |
| `logs/GenerativeExperiences/GEAvailability.log` | AI 功能状态、受限原因 | JSON |
| `logs/ModelCatalog/model_catalog_dump.txt` | 模型资源和可用配置 | 结构化文本 |
| `logs/ModelManager/model_manager_dump.json` | 推理提供者、资源、请求、会话 | JSON |
| `logs/UnifiedAsset/unified_asset_manager.log` | 资源部署、订阅、缓存、错误 | JSON |
| `logs/MobileAsset/history/*` | 资源下载与部署历史 | 文本日志 |
| `logs/Trial/*` | 功能灰度及实验策略 | 缩进文本 |
| `logs/DeviceConfiguration/**/*` | 系统及用户有效配置 | plist |
| `system_logs.logarchive/Info.plist` | 统一日志归档元数据 | XML plist |
| `system_logs.logarchive/Persist/*.tracev3` | 系统历史事件 | tracev3 |
| `system_logs.logarchive/timesync/*` | 日志时间同步 | 二进制 |
| `cr/JetsamEvent-*.ips` | 内存压力、进程终止 | JSON 诊断 |
| `cr/me/*.lite_diag` | 内存资源异常及堆栈 | Binary plist |

以下章节依次介绍上述文件的内部结构、解析技术及关联关系。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^6]: [Feedback Assistant — Apple Developer](https://developer.apple.com/feedback-assistant/)
[^7]: [Profiles and Logs — Feedback Assistant — Apple Developer](https://developer.apple.com/feedback-assistant/profiles-and-logs/)
