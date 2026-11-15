# 网络、VPN、GPS 与地区分离

### 8.1 Network Diagnostics：网络诊断

网络诊断主要用于恢复设备的网络接口、DNS、代理、VPN、蜂窝与路由状态。[^21]

**网络文件及读取内容**

| 文件 | 主要信息 |
|---|---|
| `Networking/ifconfig.txt` | 网络接口、IPv4、IPv6、MTU |
| `Networking/get-network-info.txt` | 网络服务摘要 |
| `Networking/route-info.txt` | 路由、网关、网络出口 |
| `Networking/NetworkInterfaces.plist` | 网络接口配置 |
| `Networking/preferences.plist` | 网络服务及偏好设置 |
| `Networking/com.apple.networkextension.plist` | Network Extension 状态 |
| `Networking/com.apple.networkextension.necp.plist` | NECP 网络策略 |
| `summaries/NSURLSession_logs.log` | URLSession 日志采集信息 |

主要关注：

```text
HTTPProxy
HTTPSProxy
SOCKSProxy
ProxyAutoConfigURLString
ServerAddresses
nameserver
gateway
utun
pdp_ip
en0
```

NECP（Network Extension Control Policy，网络扩展控制策略）与 Network Extension 的记录可用于分析特定应用或系统服务的网络流量策略。[^21][^22]

---

### 12.6 地区配置修改与真实位置识别的冲突（Regional Configuration–Geolocation Mismatch）

#### 12.6.1 实机地区状态

研究者通过设备区域配置调整、美国地区 Apple Account、繁体中文环境及香港网络出口，对不同系统组件记录的地区身份进行了对照。

**实机各地区识别层级的记录**

| 层级 | 实测字段或来源 | 记录值 |
|---|---|---|
| 原始硬件 | iPhone 15 Pro Max、`A3108` | 中国大陆销售机型 |
| 设备区域 | MobileGestalt `RegionCode` | `ZA` |
| 设备销售区域字段 | MobileGestalt `SalesRegion` | `ZA/A` |
| 账户地区 | `COUNTRY_BILLING` | `US` |
| 系统地区 | `DEVICE_LOCALE` | `TW` |
| 设备语言 | `DEVICE_LANGUAGE` | `zh-Hant-TW` |
| Siri 语言 | `SIRI_LANGUAGE` | `zh-TW` |
| 位置估计 | `LocalCountryEstimatesLocation` | `CN` |
| 服务基站 | `LocalCountryEstimatesServingCell` | `CN` |
| Wi-Fi 接入点 | `LocalCountryEstimatesWiFiAPs` | `CN` |
| 公网 IP 估计 | `LocalCountryEstimatesGeoIP` | `HK` |
| 综合国家估计 | `CombinedEstimate` | `CN` |
| 上次综合结果 | `LastKnownCombinedEstimate` | `CN` |

各组件记录呈现出两个同时存在的状态：**可配置的账户、语言、设备地区与网络出口指向境外环境；countryd 的位置、蜂窝、Wi-Fi 及综合国家估计继续指向中国大陆。** 设备购买地区也属于 Apple Intelligence 的官方可用性条件。[^3]

#### 12.6.2 GPS、蜂窝、Wi-Fi 与 IP 的生成机制

**GNSS/GPS 定位。** Global Navigation Satellite System（全球导航卫星系统，GNSS）通过接收卫星信号估计设备地理位置；iOS CoreLocation（核心定位框架）可结合其他定位来源提供位置服务。修改地区代码、账户国家或网络代理，不会修改设备接收到的卫星定位数据。研究记录中的 `LocalCountryEstimatesLocation=CN` 表示位置服务给出的国家估计，底层定位技术需通过独立事件进一步确定。[^15][^16]

**当前蜂窝网络。** Mobile Country Code（移动国家代码，MCC）和 Mobile Network Code（移动网络代码，MNC）用于标识蜂窝网络国家及运营商。`ServingCell` 反映当前实际接入的网络环境。SIM 卡归属地与当前接入网络还应分别检查，尤其是在漫游状态下。

**Wi-Fi 接入点。** iOS 的定位服务可利用附近 Wi-Fi 接入点与蜂窝基站的地理位置数据库辅助估计位置。网络经代理或 VPN 转发时，周边接入点的无线电环境仍保持原有地理特征。[^16]

**公网 IP。** VPN 或代理可能改变部分请求的网络出口，进而改变相应服务所看到的 IP 所属国家。研究中的 `GeoIP=HK` 与 `Location=CN`、`ServingCell=CN`、`WiFiAPs=CN` 同时出现，countryd 最终记录 `CombinedEstimate=CN`。[^21][^22]

**历史估计。** `LastKnownCombinedEstimate` 保存先前的综合国家结果。分析位置变化时，应按各 `RDEstimate.Timestamp` 建立事件顺序并记录缓存变化。

**常见配置操作与所作用的数据层**

| 操作 | 直接作用的配置或通路 | 独立运行的位置来源 |
|---|---|---|
| 修改 `RegionCode` | MobileGestalt 区域字段 | 卫星定位、服务基站、附近 Wi-Fi |
| 修改 `SalesRegion` | MobileGestalt 销售地区字段 | 原始硬件身份、实际地理环境 |
| 切换 Apple Account 地区 | 账户国家信息 | GNSS 与蜂窝接入网络 |
| 修改系统地区及语言 | Locale、设备语言、Siri 语言 | 物理地理位置 |
| 启用 VPN | 进入隧道的网络流量出口 | GNSS、Serving Cell、Wi-Fi 接入点 |
| 配置网络代理 | 使用代理的请求出口 | 卫星及无线电定位来源 |
| 调整应用定位权限 | 应用访问位置的权限 | 系统已有国家估计及蜂窝网络身份 |

更深层的位置模拟或替换涉及位置数据供应链及系统服务控制；普通地区设置不能完成这类修改，系统级干预往往需要越狱或专门的开发测试机制。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
[^15]: [Core Location — Apple Developer Documentation](https://developer.apple.com/documentation/corelocation)
[^16]: [Turn Location Services and GPS on or off — Apple Support](https://support.apple.com/en-us/102647)
[^21]: [Network Extension — Apple Developer Documentation](https://developer.apple.com/documentation/networkextension)
[^22]: [Packet tunnel provider — Apple Developer Documentation](https://developer.apple.com/documentation/networkextension/packet-tunnel-provider)
