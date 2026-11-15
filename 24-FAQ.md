# 常见问题（FAQ）

## 1. 这份研究主要在研究什么？

研究 Apple Intelligence 在国行 iPhone 上的**本地资格、功能级可用性、模型资源和实际执行**，并通过 sysdiagnose 的原始字段还原每一步。详见 [[01-Research-Overview|研究概览]]。

## 2. Apple Intelligence 的所有功能都取决于哪些因素？

设备硬件与原始销售市场、系统版本和语言、设备配置地区、账户账单国家、当前国家估计、GNSS/GPS、蜂窝基站、Wi-Fi 地理位置、IP 所在地、年龄/账户政策、资格策略、功能授权、模型资产、Trial 实验、PCC 服务授权和使用额度。详见 [[12-Feature-Matrix|完整决定因素表]]。

## 3. 从哪里查看 `COUNTRY_LOCATION` 的值？

`./logs/OSEligibility/state.plist` → `OS_ELIGIBILITY_STATE_DUMP_INPUTS` 下的 `OS_ELIGIBILITY_INPUT_COUNTRY_LOCATION`；位置来源见 `./logs/Country/countryCodeCache.plist`。详见 [[06-Countryd-Location|countryd]]。

## 4. 为什么 GeoIP 是 HK，综合地区仍为 CN？

研究资料中，Location、Serving Cell、Wi-Fi AP 三类输入为 CN，最终 Combined Estimate 为 CN；GeoIP 单独为 HK。参见 [[15-Network-Region|位置与网络]]。

## 5. 修改设备区域字段能改 GPS / 蜂窝基站 / Wi-Fi 定位吗？

设备区域缓存、GNSS 定位、蜂窝当前接入网络和周边 Wi-Fi 地理信息是不同的数据来源。实机在设备区域配置改变后，Location/ServingCell/WiFiAPs 仍报告 CN。参见 [[15-Network-Region|实机地区冲突]]。

## 6. 为什么基础资格 `ELIGIBLE`，照片扩展却报错？

Photos Extend 的 `PIADMOutfillRequest` 在 PCC 处理链路中返回了 `PCCDiffusionOperatorError.unsupportedInCurrentRegion`。参见 [[14-Photos-PCC|Photos 运行日志]]。

## 7. `.log` 一定按文本逐行读吗？

研究资料中的 `GEAvailability.log` 和 `unified_asset_manager.log` 是完整 JSON。优先检查文件头与内容结构，再选用解析器。参见 [[04-File-Formats|数据格式]]。

## 8. 哪些子目录必定存在？

本文仅列出实机归档中确认存在的目录与样本统计；核心数据集中有 `logs/`、`system_logs.logarchive/` 和 `cr/`。参见 [[03-Sysdiagnose-Directory|目录结构]]。

## 9. Windows 上如何完整读取 `.tracev3`？

将 `.tracev3` 与 UUIDText、dsc、timesync 联合解码，恢复消息与时间戳，再导出 JSONL/CSV 供本地 C# 解析。参见 [[18-Unified-Logging|统一日志]]。

## 10. 如何找系统后续增加的新功能？

枚举 GEAvailability 的全部 Use Case、OSEligibility 的全部 Domain、ModelCatalog 的全部 `Availability for` 小节并记录原始路径；通过时间线关联运行日志。参见 [[19-Windows-Parser|Windows 解析器]]。

## 11. 源码原型与论文如何分工？

主仓库 README 存放完整论文；本 Wiki 负责按功能定位资料。源码原型的 API 和输出字段见 [[19-Windows-Parser|程序设计]]。

## 12. 原始诊断能否原封不动放到公开仓库？

公开页使用脱敏后的技术证据与相对文件路径。原始归档可能包含设备唯一标识、账户令牌、精确位置与私人数据。参见 [[02-Test-Environment|发布范围]]。


---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
