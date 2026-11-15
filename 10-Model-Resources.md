# ModelCatalog / ModelManager / UnifiedAsset

### 6.6 Assets & Models：模型和资源

模型资源检查涉及三个主要组件。实机的 `./logs/ModelCatalog/model_catalog_dump.txt` 包含 **347 个**以 `Availability for` 开始的可用性小节；具体资源标识和 `ready for` 条件均按原始文本分段提取。

**ModelCatalog** 记录某个 Use Case 或模型组是否能获得相应资源。

**ModelManager** 记录模型资产、推理提供者、模型请求和会话。

**UnifiedAsset** 记录资源下载、部署、缓存和订阅状态。

三者之间的关系为：

**模型资源与推理提供者链路**

```mermaid
flowchart TD
    A["目标 Use Case"] --> B["ModelCatalog"]
    B --> C["Resource Availability"]
    C --> D["UnifiedAsset"]
    D --> E["资源部署与缓存"]
    E --> F["ModelManager"]
    F --> G["Inference Provider"]
    G --> H{"运行位置"}
    H -->|Local| I["On-device Model"]
    H -->|Remote| J["PCC / Remote Model"]
```

模型管理器中的推理提供者可以通过 `inferenceProviders[].descriptor.id` 识别。

研究样本中存在：

```text
pcc-agent-client
```

并出现：

```text
hostedOnServer = true
```

与远程模型组相关的资源包括 `noise_predictor`、`vae_encoder`、`vae_decoder`、`textencoder` 等。

---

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

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
