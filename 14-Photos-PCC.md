# Photos 高级编辑与 PCC

### 7.3 图像生成与照片编辑

照片高级编辑是本次研究中最重要的实际故障对象。[^3]

ModelCatalog 中确认存在四项主要资源：

**PhotosEdit 资源状态**

| 资源标识 | 用户功能 | ModelCatalog |
|---|---|---|
| `PhotosEdit.Infill.1p` | 图片内容填充 | `READY` |
| `PhotosEdit.Outfill.1p` | 画面扩展 | `READY` |
| `PhotosEdit.SpatialReframing.1p` | 空间重构 | `READY` |
| `PhotosEdit.Upres.1p` | 图像增强 | `READY` |

四项均包含：

```text
ready for: ["(all,all)"]
```

另有本地消除相关资源：

```text
com.apple.fm.photos.genedit.magiccleanup
```

该资源可用于分析本地 Magic Cleanup 的模型部署和执行路径。

### 7.4 Photos PCC 执行流程

**照片编辑请求处理链路**[^5]

```mermaid
flowchart TD
    A["Photos 编辑界面"] --> B{"编辑类型"}

    B -->|Clean Up| C["PIADMCleanupRequest"]
    B -->|Extend| D["PIADMOutfillRequest"]
    B -->|Reframe| E["PIADMSpatialRefinementRequest"]
    B -->|Upres| F["对应增强处理请求"]

    C --> G["检查资源与推理环境"]
    D --> G
    E --> G
    F --> G

    G --> H{"执行位置"}
    H -->|Local| I["本地模型"]
    H -->|Remote| J["PCC Client"]

    J --> K["服务端策略与授权"]
    K --> L{"请求结果"}

    I --> L
    L -->|Success| M["返回编辑结果"]
    L -->|Failure| N["记录错误码"]
```

### 7.5 已观察到的实际运行结果

下表是研究者本人对设备进行实际操作后的记录，包含启动、交互、生成与执行结果；测试结果与后续解码日志中的对应请求相互校验。

**实机功能验证结果**

| 功能 | 用户实测 |
|---|---|
| Siri AI Beta | 可进入并进行部分实际对话 |
| Siri 繁体中文文字交互 | 成功 |
| Siri 日期查询 | 成功 |
| Siri 天气查询 | 无代理时失败，代理开启后恢复 |
| Siri ChatGPT 扩展 | 后续测试中成功连接和绑定 |
| Image Playground | 成功生成图片 |
| Genmoji | 成功生成表情 |
| Image Wand | 可正常操作 |
| Photos 自然语言搜索 | 可用 |
| Photos 快速消除 | 可用 |
| Photos 高精度消除 | 执行失败 |
| Photos Extend | 执行失败 |
| Photos Reframe | 执行失败 |
| Siri Camera | 未成功使用 |
| Math Notes | 可进行手写公式计算 |

### 7.6 区域拒绝错误分析

在统一日志的照片编辑执行记录中，发现：

```text
PCCDiffusionOperatorError.unsupportedInCurrentRegion
```

对应请求包括以下类型。原始执行记录可在 `./system_logs.logarchive/Persist/*.tracev3` 解码结果中按请求名及错误名检索；本次实际匹配到的持久化日志文件尾号包括 `25ff`、`2603` 和 `260b`。

```text
PIADMOutfillRequest
PIADMSpatialRefinementRequest
```

部分请求多次出现相同错误。

该错误位于 PCC 图像生成处理链路中，是本研究确定照片扩展与空间重构执行失败性质的关键证据。

结合其他数据：

| 证据来源 | 观察结果 |
|---|---|
| OSEligibility | 核心 AI 资格域允许 |
| ModelCatalog | PhotosEdit 四项资源 READY |
| ModelManager | 存在 PCC 推理提供者 |
| countryd | 综合国家估计为 CN |
| Unified Logs | Extend / Reframe 遭遇区域拒绝 |

由此可将这两项功能的故障主要定位到**运行时区域准入阶段**。高精度消除的最终拒绝原因仍需要对应的独立执行事件确认。

---

#### 12.6.4 照片编辑运行时区域拒绝

照片编辑相关模型资源在 ModelCatalog 中呈现：

```text
PhotosEdit.Infill.1p             READY
PhotosEdit.Outfill.1p            READY
PhotosEdit.SpatialReframing.1p   READY
PhotosEdit.Upres.1p              READY
```

ModelManager 登记 `pcc-agent-client`。实际运行中分别观察到：

```text
PIADMOutfillRequest
PIADMSpatialRefinementRequest
PCCDiffusionOperatorError.unsupportedInCurrentRegion
```

实机诊断记录显示，`FOUNDATION_MODELS` 所使用的 OSEligibility 区域条件已通过，`GREYMATTER`、`AMERICIUM` 和 `SIRI_MODE` 等核心资格域返回 `ELIGIBLE`。照片扩展与空间重构随后发起具体请求，并在 PCC 图像处理链路中返回 `unsupportedInCurrentRegion`。故障位置确定为**运行时区域准入阶段**。

countryd 同时报告 `Location=CN`、`ServingCell=CN`、`WiFiAPs=CN`、`CombinedEstimate=CN`。这些持续指向中国大陆的位置与无线电环境信号，是下一阶段分析 PCC 地区策略的重点。具体拒绝输入应继续通过服务响应和请求级日志定位。

**设备地区配置与运行时区域拒绝的诊断关系**

```mermaid
flowchart TD
    A["设备区域与账户配置"] --> B["OSEligibility"]
    B --> C["基础资格域 ELIGIBLE"]
    C --> D["GEAvailability / ModelCatalog"]
    D --> E["PhotosEdit 资源 READY"]
    E --> F["照片高级编辑"]
    F --> G["Outfill / SpatialRefinement Request"]
    G --> H["PCC 图像处理链路"]

    I["Location = CN"] --> K["运行时地区环境"]
    J["Serving Cell / Wi-Fi = CN"] --> K
    L["GeoIP = HK"] --> K
    M["原始销售身份"] -.-> K
    K -.-> H
    H --> N["unsupportedInCurrentRegion"]
    N --> O["REGIONAL_BLOCK_OBSERVED"]
```

**同一研究环境下的功能运行记录**

| 功能 | 实机结果 | 主要证据层 |
|---|---|---|
| Apple Intelligence 基础资格 | `ELIGIBLE` | OSEligibility |
| Siri AI 文字交互 | 成功 | Siri 执行 |
| Siri 日期查询 | 成功 | Siri 执行 |
| Siri 天气查询 | 网络出口改变后恢复 | 网络与服务 |
| Siri ChatGPT 扩展 | 后续成功连接与绑定 | Partner 服务 |
| Image Playground | 成功生成图片 | 图像生成 |
| Genmoji | 成功生成表情 | 图像生成 |
| Image Wand | 可操作 | 图像功能 |
| Photos 自然语言搜索 | 可用 | 照片索引 |
| Photos 快速消除 | 可用 | 照片编辑 |
| Photos 高精度消除 | 执行失败 | 具体请求仍待关联 |
| Photos Extend | `unsupportedInCurrentRegion` | PCC 执行日志 |
| Photos Reframe | `unsupportedInCurrentRegion` | PCC 执行日志 |
| Siri Camera | 未成功使用 | 功能执行 |

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
[^5]: [Private Cloud Compute: A New Frontier for AI Privacy in the Cloud — Apple Security Research](https://security.apple.com/blog/private-cloud-compute/)
