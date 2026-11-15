# OSEligibility 输入与 Domain

### 5.1 数据结构

OSEligibility 是研究 Apple Intelligence 区域限制的主要数据来源之一。

**原始文件：**

```text
.\logs\OSEligibility\state.plist
```

本次采集的 `state.plist` 为 XML plist。解析 `OS_ELIGIBILITY_STATE_DUMP_DOMAINS` 可枚举 **222 个资格域**；解析 `OS_ELIGIBILITY_STATE_DUMP_INPUTS` 可枚举 **28 项输入**，并可在 `OS_ELIGIBILITY_STATE_DUMP_LAST_ANSWERS` 获取各 Domain 的状态快照。根对象包含七项主要数据。

| 根字段 | 数据内容 |
|---|---|
| `OS_ELIGIBILITY_STATE_DUMP_DOMAINS` | Domain 名称、原始 Policy 表达式 |
| `OS_ELIGIBILITY_STATE_DUMP_GLOBAL_STATE` | 全局资格状态 |
| `OS_ELIGIBILITY_STATE_DUMP_INPUTS` | 资格输入对象的描述 |
| `OS_ELIGIBILITY_STATE_DUMP_INPUT_OVERRIDES` | 输入覆盖 |
| `OS_ELIGIBILITY_STATE_DUMP_LAST_ANSWERS` | 最后一次计算的答案及条件状态 |
| `OS_ELIGIBILITY_STATE_DUMP_MOBILE_ASSET` | 资格相关资源信息 |
| `OS_ELIGIBILITY_STATE_DUMP_OVERRIDES` | Domain 级覆盖信息 |

**重要的数据表示特征：** `INPUTS` 内不少值是 Objective-C 对象的文字描述，例如 `LocatedCountryInput`、`CountryBillingInput`，而 `DOMAINS` 中的 Policy 也是嵌套表达式文本。`LAST_ANSWERS` 则提供相对规整的结构化字典。

### 5.2 全部 28 项资格输入

**OSEligibility 输入字段分类**

| 输入类别 | 原始字段 |
|---|---|
| 国家及地区 | `COUNTRY_BILLING`、`COUNTRY_LOCATION`、`PRECISE_LOCATION`、`INITIAL_SETUP_LOCATION`、`SHIPTO_LOCATION`、`DEVICE_REGION_CODE`、`DEVICE_LOCALE` |
| 设备能力 | `DEVICE_CLASS`、`DEVICE_TYPE`、`CELLULAR_CAPABLE_DEVICE`、`CHINA_CELLULAR`、`GENERATIVE_MODEL_SYSTEM`、`HAS_LINWOOD` |
| Siri 与语言 | `DEVICE_LANGUAGE`、`SIRI_LANGUAGE`、`DEVICE_AND_SIRI_LANGUAGE_MATCH`、`DEVICE_SIRI_MODE` |
| 系统环境 | `EXTERNAL_BOOT_DRIVE`、`SHARED_IPAD`、`GREYMATTER_ON_QUEUE`、`PHONE_APP_REMOVAL` |
| 年龄及账户 | `AGE_ASSURANCE_AREA_ID`、`BIRTHDATE`、`IS_CHILD`、`IS_TEEN`、`IS_AGE_VERIFIED_ADULT`、`IS_ACCOUNT_ELIGIBILE_FOR_AGE_ASSURANCE`、`IS_CONNECTED_TO_AGE_VERIFIED_ADULT` |

所有字段在 `INPUTS` 中使用 `OS_ELIGIBILITY_INPUT_` 前缀。

例如：

```text
OS_ELIGIBILITY_INPUT_COUNTRY_LOCATION
OS_ELIGIBILITY_INPUT_DEVICE_REGION_CODE
OS_ELIGIBILITY_INPUT_SIRI_LANGUAGE
```

---

### 5.5 主要 Apple Intelligence 资格域

**核心 Domain 与样本计算结果**

| Domain | 编号 | 研究内容 | 答案 |
|---|---|---|---|
| `GREYMATTER` | 122 | Apple Intelligence 基础能力 | `ELIGIBLE` |
| `AMERICIUM` | 96 | 智能服务及 Siri 相关能力 | `ELIGIBLE` |
| `SIRI_MODE` | 155 | Siri 模式资格 | `ELIGIBLE` |
| `FOUNDATION_MODELS` | 130 | Foundation Models 资格 | `ELIGIBLE` |
| `SIRI_WITH_APP_INTENTS` | — | Siri 应用操作资格 | `ELIGIBLE` |
| `DUBNIUM` | 106 | Watch 相关资格 | `NOT_ELIGIBLE` |

其中 `GREYMATTER`、`AMERICIUM` 和 `SIRI_MODE` 的 Policy 包括设备类别、语言、Siri 状态、区域条件及其他能力检查。

例如，`SIRI_MODE` 的 `LAST_ANSWERS` 中可观察到：

```text
COUNTRY_BILLING       = ELIGIBLE
COUNTRY_LOCATION      = NOT_ELIGIBLE
DEVICE_REGION_CODE    = ELIGIBLE
SIRI_LANGUAGE         = ELIGIBLE

Final Answer          = ELIGIBLE
```

最终答案由对应 Domain 的完整 Policy 树决定。

### 5.6 其他地区及监管资格域

**地区与监管策略**

| Domain | 主要判断逻辑 | 样本答案 |
|---|---|---|
| `LANTHANUM` | `COUNTRY_LOCATION ∈ CN` | `ELIGIBLE` |
| `AI_LABELING` | `REGION ∈ CH OR (BILLING ∈ CN AND LOCATION ∈ CN)` | `NOT_ELIGIBLE` |
| `XENON` | 多地区排除及 `GracePeriodPolicy` | `NOT_ELIGIBLE` |
| `CALCIUM` | 设备类别、`REGION=CH`、`CHINA_CELLULAR` | `NOT_ELIGIBLE` |
| `FLEROVIUM` | 位置或账单国家属于 US、GB | `ELIGIBLE` |
| `RUBIDIUM` | 设备地区排除和账单地区白名单 | `ELIGIBLE` |

年龄保证系统还使用：

```text
ADULT_AGE_VERIFICATION_REQUIRED
AGE_ASSURANCE_JURISDICTION_LIFECYCLE
AGE_ASSURANCE_REGULATORY_FEATURES
MOLYBDENUM
```

主要涉及年龄保证地区、精确位置、出生日期、账户年龄状态及家长管理资格。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
