# 所有原始字段的路径索引

## 附录 B：原始字段定位与解析索引

表 B-1 以**解压后的 sysdiagnose 根目录 `./`** 为路径基准；MobileGestalt 与设备恢复日志属于单独采集的实机记录，不使用归档压缩包名称。

| 研究信息 | 相对文件路径 | 解析类型 | 直接查询位置或规则 |
|---|---|---|---|
| 设备系统 Build | 设备识别及恢复日志（实机记录） | 键值文本 | `Firmware version`、`Product Build`、IPSW 文件名 |
| Eligibility 资格输入 | `./logs/OSEligibility/state.plist` | XML plist | `OS_ELIGIBILITY_STATE_DUMP_INPUTS` 下所有 Key |
| Domain 策略原文 | `./logs/OSEligibility/state.plist` | XML plist / 策略文本 | `OS_ELIGIBILITY_STATE_DUMP_DOMAINS[Domain]` |
| Domain 最终答案 | `./logs/OSEligibility/state.plist` | XML plist | `OS_ELIGIBILITY_STATE_DUMP_LAST_ANSWERS[Domain].os_eligibility_answer_t` |
| Domain 各输入条件 | 同上 | XML plist | `...LAST_ANSWERS[Domain].status[Input]` |
| 国家位置估计 | `./logs/Country/countryCodeCache.plist` | Binary plist / NSKeyedArchiver | `$top.root` → `$objects[UID]` → `LocalCountryEstimatesLocation` |
| 当前基站国家 | 同上 | NSKeyedArchiver | `LocalCountryEstimatesServingCell` |
| Wi-Fi AP 估计国家 | 同上 | NSKeyedArchiver | `LocalCountryEstimatesWiFiAPs` |
| GeoIP 估计国家 | 同上 | NSKeyedArchiver | `LocalCountryEstimatesGeoIP` |
| 综合国家结果 | 同上 | NSKeyedArchiver | `CombinedEstimate`、`LastKnownCombinedEstimate` |
| 设备及销售地区 | 两份 MobileGestalt 配置快照（设备单独导出） | Binary plist | `CacheExtra` 已知哈希映射；`CacheData` 字节偏移 |
| AI 总状态 | `./logs/GenerativeExperiences/GEAvailability.log` | JSON | `availability.topLevel`、`availability.detailed` |
| AI 子功能资源 | 同上 | JSON | `availability.cached.useCaseBlockList["Assets ready"]` |
| AI 子功能限制原因 | 同上 | JSON | `...useCaseBlockList["Unified Reasons"][UseCase]` |
| 具体模型是否 Ready | `./logs/ModelCatalog/model_catalog_dump.txt` | 分段文本 | `Availability for <ResourceIdentifier>:`、`ready for` |
| 当前推理提供者 | `./logs/ModelManager/model_manager_dump.json` | JSON | `inferenceProviders[]` 按 `descriptor.id` 检索 |
| 资源加载与推理请求 | 同上 | JSON | `assets[]`、`requests[]`、`runningRequests[]`、`remoteRequests[]` |
| 资源下载、缓存和部署 | `./logs/UnifiedAsset/unified_asset_manager.log` | JSON | `AssetSetTokens`、`PersistedAssetInfo`、`SystemAssets` |
| MobileAsset 历史 | `./logs/MobileAsset/history/` | 文本 | `op`、`set`、`error_domain`、`error_code` |
| Trial 开关和实验 | `./logs/Trial/*` | 缩进文本 | `namespace`、`factor`、`levelValue`、`treatment` |
| 系统及用户生效配置 | `./logs/DeviceConfiguration/{System,User}/EffectiveConfigurations/` | plist | `EffectiveValues`、`EffectivePriorities`、`EffectiveBlame` |
| 归档元数据 | `./system_logs.logarchive/Info.plist` | XML plist | `ArchiveIdentifier`、`PersistMetadata`、`SignpostMetadata` |
| 真实日志事件 | `./system_logs.logarchive/Persist/*.tracev3` | tracev3 | 按时间、进程、子系统、消息和请求类型筛选解码事件 |
| 时间戳同步 | `./system_logs.logarchive/timesync/*.timesync` | 二进制 | timesync 参考时间与 Mach 时间转换 |
| UUIDText / 共享缓存文本 | `./system_logs.logarchive/00–FF/*`、`./system_logs.logarchive/dsc/*` | 二进制 | 由 tracev3 的 UUID / 字符串引用联合定位 |
| Jetsam 内存压力 | `./cr/JetsamEvent-*.ips` | 诊断 JSON | `memoryStatus`、`processes[]` |
| 进程内存异常 | `./cr/me/*.lite_diag` | Binary plist | `MemoryResourceExceptionMetaData` 下 `MRE_*` |
| 外部网络接口信息 | 补充采集的 `./logs/Networking/` | 文本与 plist | `ifconfig`、路由、`NetworkInterfaces.plist`、网络偏好 |
| 跨文件关联结果 | Windows 分析器输出目录 | JSON / JSONL | `evidence.jsonl`、`regions.jsonl`、`report.json` |

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
