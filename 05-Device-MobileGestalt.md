# 设备硬件与 MobileGestalt

### 4.1 多维地区输入

iOS 内部的地区信息来自不同数据源。为了研究资格系统与服务端授权，需要分别保存设备配置地区、销售地区、账户地区、国家位置和网络出口地区。

**研究设备的地区输入**

| 变量 | 实机记录 | 原始来源 |
|---|---|---|
| `DEVICE_REGION_CODE` | `ZA` | OSEligibility |
| `RegionCode` | `ZA` | MobileGestalt |
| `SalesRegion` | `ZA/A` | MobileGestalt |
| `COUNTRY_BILLING` | `US` | Apple 账户资格输入 |
| `COUNTRY_LOCATION` | `CN` | countryd / OSEligibility |
| `DEVICE_LOCALE` | `TW` | 系统本地化配置 |
| `SIRI_LANGUAGE` | `zh-TW` | Siri 语言输入 |
| `CHINA_CELLULAR` | `N` | OSEligibility |
| `PRECISE_LOCATION` | 空集合，confidence 2 | OSEligibility |

研究期间使用 GestaltX 导出设备修改前后的 MobileGestalt 状态并逐字节比较 `CacheData`。表中 OSEligibility 字段来自 `./logs/OSEligibility/state.plist`，位置估计来自 `./logs/Country/countryCodeCache.plist`。

### 4.2 MobileGestalt 地区缓存

MobileGestalt 是 Apple 系统用于提供设备能力、硬件特征及部分配置属性的机制。

研究者使用 GestaltX 导出其缓存数据，主要对象为：

```text
CacheUUID
CacheVersion
CacheData
CacheExtra
GestaltXDeviceProof
```

其中 `CacheExtra` 使用哈希化的属性键。

**研究样本中已确认的字段映射**

| CacheExtra Key | 字段名称 | 研究用途 |
|---|---|---|
| `h63QSdBCiT/z0WU6rdQv6Q` | `RegionCode` | 设备区域配置 |
| `yK+xavymRGZ3xWc1tb8XDg` | `SalesRegion` | 销售地区配置 |
| `xNN67KktpWp7syTT3S1BFA` | `ProductType` | 硬件型号 |

`CacheData` 保存二进制缓存内容。在前后两份导出中，研究者观察到两个字节发生变化。

**CacheData 差异**

| 相对偏移 | 早期导出 | 后期导出 |
|---|---|---|
| `0xBF8` | `0x01` | `0x00` |
| `0xFD0` | `0x00` | `0x01` |

这两个偏移曾被用于研究 `green-tea`、`not-green-tea` 等区域相关缓存标记。当前可直接确认的是缓存字节差异；具体标记名称与偏移之间的映射仍需要针对 `iPhone16,2` 的缓存布局验证。

---

### 4.5 DeviceConfiguration：系统和用户配置快照

系统有效配置位于 `./logs/DeviceConfiguration/{System,User}/EffectiveConfigurations/`，按配置命名空间分组。单个命名空间的 `EffectiveConfiguration/` 目录主要包含：

| 文件 | 可读取信息 |
|---|---|
| `EffectiveValues.plist` | 当前生效的配置值与设置项 |
| `EffectivePriorities.plist` | 对应值的优先级 |
| `EffectiveBlame.plist` | 该配置值的来源或归因信息 |

可通过递归枚举 `com.apple.<Namespace>`，将三个 plist 中的键按相同字段路径关联。研究样本涉及 `com.apple.modelcatalog`、`com.apple.AudioIntelligence` 等命名空间。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
