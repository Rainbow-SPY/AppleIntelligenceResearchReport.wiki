# countryd 国家估计与来源

### 4.3 countryd：国家位置估计

countryd 是系统国家估计机制，负责收集定位、蜂窝、Wi-Fi、IP 等来源提供的国家信息。[^15][^16]

**原始文件：**

```text
.\logs\Country\countryCodeCache.plist
```

研究样本中的 NSKeyedArchiver 根对象为 `RDCachedData`，内部存储多个 `RDEstimate` 对象。

**countryd 国家估计**

| 来源 | 字段 | 国家结果 | Priority |
|---|---|---|---|
| 定位 | `LocalCountryEstimatesLocation` | `CN` | 4 |
| 当前服务基站 | `LocalCountryEstimatesServingCell` | `CN` | 2 |
| Wi-Fi 接入点 | `LocalCountryEstimatesWiFiAPs` | `CN` | 1 |
| 公网 IP | `LocalCountryEstimatesGeoIP` | `HK` | 5 |
| 附近基站 | `LocalCountryEstimatesNearbyCells` | 无记录 | — |
| 其他设备估计 | `PeerEstimates` | 空对象 | — |
| 综合国家估计 | `CombinedEstimate` | `CN` | — |
| 上次综合结果 | `LastKnownCombinedEstimate` | `CN` | — |

每条 `RDEstimate` 记录包含 `CountryCode`、`Priority`、`Timestamp` 和 `Disputed`。[^17]

其中 `Priority` 是归档中的优先级属性。`CombinedEstimate` 是系统保存的组合结果，实际合成算法需要结合 `countryd` 的实现及运行时记录研究。

### 4.4 国家估计与资格输入的关系

**countryd 国家估计与资格输入链路**

```mermaid
flowchart TD
    L["CoreLocation / Location"] --> C["countryd"]
    S["Serving Cell"] --> C
    W["Wi-Fi AP Estimates"] --> C
    I["GeoIP"] --> C
    P["Peer Estimates"] --> C

    C --> E["CombinedEstimate"]
    E --> F["COUNTRY_LOCATION"]
    F --> G["OSEligibility Input"]
    G --> H["Policy Evaluation"]
    H --> J["Eligibility Answer"]
```

账户国家和设备地区则通过各自的输入渠道参与资格计算。

相关数据可统一表示为：

$$
\mathcal{R} =
\{
R_{\mathrm{device}},
R_{\mathrm{sales}},
R_{\mathrm{billing}},
R_{\mathrm{location}},
R_{\mathrm{IP}}
\}
$$

其中各变量代表独立的地区信号。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^15]: [Core Location — Apple Developer Documentation](https://developer.apple.com/documentation/corelocation)
[^16]: [Turn Location Services and GPS on or off — Apple Support](https://support.apple.com/en-us/102647)
[^17]: [NSDate.timeIntervalSinceReferenceDate — Apple Developer Documentation](https://developer.apple.com/documentation/foundation/nsdate/timeintervalsincereferencedate-swift.type.property)
