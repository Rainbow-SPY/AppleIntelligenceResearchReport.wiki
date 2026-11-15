# iOS sysdiagnose × Apple Intelligence 研究 Wiki

本 Wiki 基于一台中国大陆销售的 **iPhone 15 Pro Max（`iPhone16,2`，`A3108`）** 的实机诊断，按专题整理 Apple Intelligence、系统资格、地区识别、模型资源和运行时错误。完整论文置于主仓库的 `README.md`，这里提供可直接查阅的技术页面。

## 按问题阅读

| 想了解什么 | 页面 |
|---|---|
| 先了解整个研究 | [[01-Research-Overview|研究概览]]、[[02-Test-Environment|实机环境]] |
| sysdiagnose 有哪些目录、文件？ | [[03-Sysdiagnose-Directory|文件目录]] |
| 如何解析 plist、KeyedArchive 和 tracev3？ | [[04-File-Formats|plist / JSON]]、[[18-Unified-Logging|Unified Logs]] |
| 资格由什么控制？ | [[07-OSEligibility-Inputs|资格输入]]、[[08-Policy-Logic|Policy 逻辑]] |
| 账户地区、IP、GPS、基站为什么不同？ | [[06-Countryd-Location|countryd]]、[[15-Network-Region|位置与网络]] |
| Apple Intelligence 每项功能受哪些因素影响？ | [[11-Six-Layer-Model|六层模型]]、[[12-Feature-Matrix|功能矩阵]] |
| 为什么照片扩展／重构请求被拒绝？ | [[14-Photos-PCC|Photos PCC]] |
| 怎样用 C# 建立本地解析器？ | [[19-Windows-Parser|Windows 解析器]]、[[22-Field-Index|字段索引]] |
| 直接查看实机结论 | [[21-Experimental-Results|实机测试结果]] |

## 主要实测事实

| 研究对象 | 核心记录 |
|---|---|
| 原始硬件 | `iPhone16,2`、`A3108` |
| 设备区域配置 | `RegionCode=ZA`、`SalesRegion=ZA/A` |
| Apple 账户账单国家 | `COUNTRY_BILLING=US` |
| countryd 国家估计 | `Location=CN`、`ServingCell=CN`、`WiFiAPs=CN`、`GeoIP=HK`、`CombinedEstimate=CN` |
| OSEligibility | `GREYMATTER`、`AMERICIUM`、`SIRI_MODE`、`FOUNDATION_MODELS` 均为 `ELIGIBLE` |
| ModelCatalog | `PhotosEdit.Infill`、`Outfill`、`SpatialReframing`、`Upres` 为 READY |
| Unified Logs | `PIADMOutfillRequest`、`PIADMSpatialRefinementRequest` 返回 `unsupportedInCurrentRegion` |

## 整体证据链

```mermaid
flowchart TD
    A["sysdiagnose 与实机记录"] --> B["plist / JSON / text / logarchive 解析"]
    B --> C["设备、账户与国家位置输入"]
    C --> D["OSEligibility Policy"]
    D --> E["GEAvailability Use Case"]
    E --> F["ModelCatalog / ModelManager / UnifiedAsset"]
    F --> G["实际请求与 Unified Logs"]
    G --> H["具体功能结果和故障定位"]
```

## Wiki 导航

**资料结构**：[[03-Sysdiagnose-Directory|目录]] · [[04-File-Formats|格式]] · [[22-Field-Index|字段索引]]

**资格地区**：[[05-Device-MobileGestalt|设备]] · [[06-Countryd-Location|countryd]] · [[07-OSEligibility-Inputs|输入]] · [[08-Policy-Logic|Policy]] · [[15-Network-Region|网络]]

**AI 功能**：[[09-GEAvailability|GEAvailability]] · [[10-Model-Resources|模型]] · [[11-Six-Layer-Model|六层模型]] · [[12-Feature-Matrix|功能矩阵]] · [[13-Siri-AI|Siri]] · [[14-Photos-PCC|Photos]]

**研究与开发**：[[18-Unified-Logging|日志]] · [[19-Windows-Parser|C#]] · [[20-Evidence-Correlation|证据链]] · [[21-Experimental-Results|实测]] · [[24-FAQ|FAQ]]

**其他**：[[25-Glossary|术语]] · [[26-References|参考文献]] · [[27-Publish-Wiki|发布教程]]
