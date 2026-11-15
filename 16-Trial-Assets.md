# Trial、MobileAsset 与配置

### 8.2 Trial：功能灰度与实验

Trial 是 Apple 系统中用于配置功能发布、实验参数与实验分组的机制之一。

主要文件：

```text
logs/Trial/trial-rollout-info.log
logs/Trial/trial-experiment-info.log
logs/Trial/trial-pcc-experiment-info.log
logs/Trial/trial-server-side-experiment-info.log
logs/Trial/trial-experiment-history.log
```

主要字段：

| 字段 | 研究含义 |
|---|---|
| `rollout` | 功能灰度配置 |
| `status` | 灰度状态 |
| `namespace` | 参数所属命名空间 |
| `factor` | 实验参数 |
| `levelValue` | 参数实际取值 |
| `experiment` | 实验标识 |
| `treatment` | 实验分组 |
| `factorPackId` | 参数包标识 |

这类信息适合按缩进文本解析，恢复 Rollout、Namespace 和 Factor 之间的父子关系。

### 8.3 MobileAsset 与 UnifiedAsset

MobileAsset 负责系统资源的获取、更新及部署管理。

通过 `./logs/MobileAsset/history/MAAutoAsset_*_History_*.log` 中的键值记录可提取：

```text
time
op
client
set
error_domain
error_code
error_desc
targetOSVersion
targetBuild
```

`./logs/UnifiedAsset/unified_asset_manager.log` 使用 JSON 编码，根对象保存：

```text
AssetSetConfiguration
AssetSetIdentifiers
AssetSetTokens
PersistedAssetInfo
SystemAssets
Subscriptions
Errors
```

二者能够共同描述一个模型资产的下载历史、当前缓存状态和部署结果。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
