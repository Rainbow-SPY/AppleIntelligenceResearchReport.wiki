# GEAvailability 及 Use Case

### 6.5 Generative Availability：功能级准入

**原始文件：**

```text
.\logs\GenerativeExperiences\GEAvailability.log
```

该文件是完整 JSON。

核心路径：

```text
availability
  .cached
  .useCaseBlockList
```

下级包含：

```text
Assets ready
Unified Reasons
Policy limited
Access not granted
Updated since boot
```

研究样本中有 63 项 `Assets ready` 记录，另外两个 Partner Use Case 包含原因信息。

| Use Case | 原始原因 |
|---|---|
| `com.apple.Settings.AppleIntelligence.Partner.ChatGPT` | `useCaseDoesNotAllowCurrentIPCountryCode` |
| `com.apple.Settings.AppleIntelligence.Partner.Snowflake` | `partnerNotSelected` |

第一条反映功能级 IP 国家限制；第二条表示对应伙伴未被选择。

这两条记录展示了功能策略中**地区拒绝**和**伙伴配置状态**两种不同的判定结果。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
