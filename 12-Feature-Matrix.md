# 全部主要功能与决定因素

### 12.5 Apple Intelligence 功能可用性的决定因素（Determinants of Apple Intelligence Feature Availability）

结合资格策略、设备配置、功能用例、资源目录及实际执行记录，可将影响因素分为硬件与购买身份、系统环境、地理位置与网络、账户政策、资源授权及执行条件六类。Apple 的官方支持说明提供设备、系统、语言及购买地区要求；实机原始文件提供这些输入在系统内部的具体值。[^1][^3][^4]

**Apple Intelligence 功能可用性的主要决定因素**

| 决定因素 | 英文名称 | 关键输入或文件 | 对功能的影响 |
|---|---|---|---|
| 设备硬件型号 | Hardware Model | `ProductType`、`DEVICE_CLASS`、`DEVICE_TYPE` | 芯片、设备类别及特定硬件能力 |
| 原始购买地区 | Original Purchase Region | 硬件区域型号、销售记录 | 设备购买市场相关的服务规则 |
| 设备配置地区 | Device Region Code | `DEVICE_REGION_CODE`、MobileGestalt `RegionCode` | OSEligibility 的区域条件 |
| 设备销售地区字段 | Sales Region | MobileGestalt `SalesRegion` | 设备销售区域配置 |
| Apple 账户地区 | Apple Account Country/Region | `COUNTRY_BILLING` | 账户地区资格与部分服务授权 |
| 当前国家位置 | Current Country Estimate | `COUNTRY_LOCATION`、`CombinedEstimate` | 位置相关的资格策略及地区判断 |
| 卫星与系统定位 | GNSS/GPS and Location Services | CoreLocation、`LocalCountryEstimatesLocation` | 地理位置来源的国家估计 |
| 当前服务基站 | Serving Cellular Network | `LocalCountryEstimatesServingCell`、MCC/MNC | 当前蜂窝接入地的国家身份 |
| 附近蜂窝网络 | Nearby Cell Estimates | `LocalCountryEstimatesNearbyCells` | 周边蜂窝网络的位置线索 |
| Wi-Fi 接入点地理位置 | Wi-Fi Access Point Geolocation | `LocalCountryEstimatesWiFiAPs` | 周边无线网络位置估计 |
| 公网 IP 国家 | IP Geolocation | GeoIP、IP Country Code | 网络出口与功能服务的 IP 地区检查 |
| 历史国家估计 | Cached Country Estimate | `LastKnownCombinedEstimate` | 国家估计历史状态 |
| 系统地区 | Device Locale | `DEVICE_LOCALE` | 本地化和部分资格条件 |
| 设备与 Siri 语言 | Device and Siri Language | `DEVICE_LANGUAGE`、`SIRI_LANGUAGE` | 语言支持与模型配置 |
| 系统版本 | Operating System Version | OS Version、Build | 功能存在性与版本兼容性 |
| 生成模型系统能力 | Generative Model Capability | `GENERATIVE_MODEL_SYSTEM`、`HAS_LINWOOD` | 系统级模型能力 |
| 蜂窝设备分类 | Cellular Device Classification | `CHINA_CELLULAR` | 特定地区及设备政策 |
| 年龄与账户状态 | Age and Account Eligibility | `BIRTHDATE`、`IS_CHILD`、`IS_TEEN` 等 | 年龄政策及账户限制 |
| 系统资格域 | System Eligibility Policy | `GREYMATTER`、`FOUNDATION_MODELS`、`SIRI_MODE` | 本地 Policy 结果 |
| 功能级授权 | Feature-Level Availability | GEAvailability、Use Case | 每个子功能的独立授权状态 |
| 灰度发布与实验 | Feature Rollout and Experiment | Trial Namespace、Factor、Treatment | 功能发布及实验参数 |
| 模型与资产状态 | Model and Asset Readiness | ModelCatalog、UnifiedAsset | 推理资源是否就绪 |
| 推理提供者 | Inference Provider | ModelManager、`pcc-agent-client` | 本地或云端推理路径 |
| 云端服务政策 | Cloud Service Policy | PCC、请求响应和日志 | 服务端地区、访问策略及运行限制 |
| 使用额度 | Usage Quota | 服务响应、请求状态 | 远程推理配额 |
| 实际执行环境 | Runtime Context | 请求参数、网络、权限、错误码 | 最终功能执行结果 |

**用户可见功能与重点检查因素**

| 功能组 | 重点检查项目 |
|---|---|
| Apple Intelligence 基础功能 | 硬件、系统版本、语言、设备地区、账户地区、资格域 |
| Siri AI | Siri 模式、语言、账户政策、年龄、对话模型及云端服务 |
| 写作工具 | `textComposition.*`、语言、授权、模型 |
| 图乐园与个性化生成 | `ImagePlayground.Creation.*`、图像模型、内容政策及额度 |
| Genmoji | `VisualGeneration.KeyboardEmojiGenerator`、图像生成资源 |
| Image Wand | `handwriting.synthesis`、手写输入与视觉资源 |
| 照片快速消除 | Infill / Magic Cleanup、本地处理环境 |
| 照片高精度消除 | 具体请求模式、对应模型、远程处理与结果 |
| 照片扩展 | `PhotosEdit.Outfill.1p`、`PIADMOutfillRequest`、PCC 地区策略 |
| 照片空间重构 | `PhotosEdit.SpatialReframing.1p`、`PIADMSpatialRefinementRequest` |
| 照片自然语言搜索 | 照片索引、`memoryCreation.QueryUnderstanding` |
| 视觉智能 | 视觉模型、设备能力、权限、服务准入 |
| 邮件、信息与通知摘要 | `summarization.*`、`classification.*`、语言和内容权限 |
| 实时翻译 | 系统与设备支持、语言对、音频或通信入口 |
| ChatGPT 扩展 | Partner Use Case、IP 国家、授权和第三方服务状态 |
| 智能快捷指令 | Foundation Models、App Intents、模型类型和操作权限 |

---

### 7.1 功能组划分

研究根据用户可见功能和系统内部用例，将 Apple Intelligence 分为以下类别。

**主要功能组**[^3][^4]

| 功能类别 | 用户可见能力 | 主要内部用例或资源 |
|---|---|---|
| Siri AI | 智能对话、个人上下文、屏幕理解 | `Siri.Conversation`、Siri 相关服务 |
| 写作工具 | 改写、校对、摘要、智能回复 | `textComposition.*` |
| 图乐园 | 文本生成图片、个性化图片 | `ImagePlayground.Creation.*` |
| Genmoji | 根据描述生成表情 | `VisualGeneration.KeyboardEmojiGenerator` |
| Image Wand | 手绘及上下文图像生成 | `handwriting.synthesis` |
| 照片编辑 | 消除、扩展、空间重构、增强 | `PhotosEdit.*` |
| 邮件和信息 | 摘要、分类、智能回复 | `summarization.*`、`classification.*` |
| 通知 | 摘要和优先级识别 | Notification Use Case |
| 视觉智能 | 图像内容理解 | `VisualIntelligence.*` |
| 快捷指令 | AI 生成操作及模型调用 | App Intents、Foundation Models |
| 第三方扩展 | ChatGPT 等伙伴服务 | `Partner.*` |

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^1]: [识别你的 iPhone 机型 — Apple 支持（中国）](https://support.apple.com/zh-cn/108044)
[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
[^4]: [How to get Siri AI — Apple Support](https://support.apple.com/en-us/127893)
