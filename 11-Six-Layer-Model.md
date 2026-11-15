# Apple Intelligence 六层判定模型

### 6.1 模型定义

针对具体功能 \(F\)，建立以下诊断模型：

$$
F=H\land O\land E_F\land G_F\land A_F\land X_F
$$

其中：

| 符号 | 完整名称 | 研究含义 |
|---|---|---|
| `H` | Hardware Capability（硬件能力） | 目标设备的计算与硬件条件 |
| `O` | Operating System Compatibility（操作系统兼容性） | 系统版本、语言、平台和功能配置 |
| `E_F` | Feature Eligibility（功能资格） | OSEligibility 对应的策略答案 |
| `G_F` | Generative Availability（生成式功能可用性） | 功能级授权、资源登记和策略限制 |
| `A_F` | Assets and Model Readiness（资产与模型就绪） | 所需模型、依赖资产及推理提供者 |
| `X_F` | Runtime Execution（运行时执行） | 请求实际提交、执行和返回结果 |

这是本文提出的诊断模型，主要用于建立系统化的证据分析顺序。

### 6.2 Hardware：硬件条件

在 iOS 27 中，Apple Intelligence 支持 iPhone 15 Pro、15 Pro Max、iPhone 16 系列及后续兼容机型。部分高级能力另有更高的设备要求。[^3][^4][^1][^3]

研究所需的硬件字段主要有：

| 字段 | 判断用途 |
|---|---|
| `ProductType` | 确定实际硬件型号 |
| `DEVICE_CLASS` | 判断平台类别 |
| `DEVICE_TYPE` | 判断特定硬件类别 |
| `GENERATIVE_MODEL_SYSTEM` | 判断生成模型系统能力 |
| `HAS_LINWOOD` | 检查 Linwood 能力状态 |
| `DEVICE_SIRI_MODE` | 检查 Siri 模式配置 |

### 6.3 Operating System：系统环境条件

操作系统检查由以下因素组成：[^3][^4]

$$
O_F=
OS_F\land Language_F\land Configuration_F
$$

其中：

| 条件 | 数据 |
|---|---|
| 系统支持 | iOS 版本、Build、目标功能最低要求 |
| 语言支持 | `DEVICE_LANGUAGE`、`SIRI_LANGUAGE` |
| 语言匹配 | `DEVICE_AND_SIRI_LANGUAGE_MATCH` |
| 功能配置 | Siri 模式、系统设置、相关框架 |
| 资源空间 | 目标模型所需的设备存储空间 |

Apple 的 iOS 27 文档要求设备语言和 Siri 语言满足支持条件。Siri AI Beta 另有独立的语言、账户区域及功能支持要求。[^3][^4]

### 6.4 Eligibility：系统资格条件

`E_F` 主要来自 `state.plist` 的 Domain Policy 和 `LAST_ANSWERS`。

资格域的完整计算路径为：

```text
目标功能
    ↓
关联 Eligibility Domain
    ↓
读取 Policy
    ↓
加载 Input
    ↓
执行 And / Or / Not / GracePeriod
    ↓
计算 Eligibility Answer
```

对多个资格域构成的功能，可进一步定义：

$$
E_F=\operatorname{PolicyCombine}(E_{D_1},E_{D_2},\ldots,E_{D_n})
$$

其中 `PolicyCombine` 由目标功能的实际资格策略确定。

---

### 6.7 Execution：运行时执行

实际请求可能经过本地模型或远程推理服务。[^5][^18]

PCC 的运行架构涉及经过验证的计算节点、请求加密、软件证明及云端模型执行。[^2]苹果在 Private Cloud Compute 安全研究中详细介绍了该体系的设计与处理流程。[^5]

执行状态可以表示为：

$$
X_F=\operatorname{Result}(Request_F,Context_t)
$$

其中 `Context_t` 表示请求发生时的设备、网络和服务环境。

**Apple Intelligence 六层判定模型**

```mermaid
flowchart TD
    A["目标功能 F"] --> H{"H: Hardware?"}
    H -->|No| H0["UNSUPPORTED_HARDWARE"]
    H -->|Yes| O{"O: Operating System?"}

    O -->|No| O0["UNSUPPORTED_OS"]
    O -->|Yes| E{"E_F: Eligibility?"}

    E -->|No| E0["NOT_ELIGIBLE"]
    E -->|Yes| G{"G_F: Availability?"}

    G -->|No| G0["RESTRICTED"]
    G -->|Yes| M{"A_F: Assets and Models?"}

    M -->|No| M0["MODEL_UNAVAILABLE"]
    M -->|Yes| X{"X_F: Execution?"}

    X -->|Success| S["SUCCESS"]
    X -->|Failure| F1["ERROR"]
    F1 --> F2["Region / Access / Quota / Runtime"]
```

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^1]: [识别你的 iPhone 机型 — Apple 支持（中国）](https://support.apple.com/zh-cn/108044)
[^2]: [Expanding Private Cloud Compute — Apple Security Research](https://security.apple.com/blog/expanding-pcc/)
[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
[^4]: [How to get Siri AI — Apple Support](https://support.apple.com/en-us/127893)
[^5]: [Private Cloud Compute: A New Frontier for AI Privacy in the Cloud — Apple Security Research](https://security.apple.com/blog/private-cloud-compute/)
[^18]: [Foundation Models — Apple Developer Documentation](https://developer.apple.com/documentation/foundationmodels)
