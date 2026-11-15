# Policy 逻辑与区域资格门

### 5.3 Policy 表达式

OSEligibility 的资格判定通过嵌套策略进行。

**Policy 语法**

| Policy | 定义 |
|---|---|
| `InputPolicy` | 对指定输入执行比较 |
| `AndPolicy` | 所有子条件同时满足 |
| `OrPolicy` | 任一子条件满足 |
| `NotPolicy` | 子条件取反 |
| `inArray` | 单个输入属于指定集合 |
| `anyInArray` | 数组输入至少有一个元素属于指定集合 |
| `AISupportedLanguagesPolicy` | 执行设备与 Siri 语言资格检查 |
| `GracePeriodPolicy` | 应用宽限期状态与时间规则 |
| `notSetAnswer` | 输入未设置时采用的指定答案 |
| `isControlFlow` | 标记策略节点的控制流语义 |

资格计算可表示为：

$$
E_D=\operatorname{Eval}(Policy_D,Inputs)
$$

其中 \(D\) 表示某个资格域。

### 5.4 FOUNDATION_MODELS 区域策略

研究样本中，`FOUNDATION_MODELS`（Domain 130）存在如下策略：

```text
NotPolicy(
    OrPolicy(
        DEVICE_REGION_CODE inArray(CH),
        AndPolicy(
            COUNTRY_BILLING inArray(CN),
            COUNTRY_LOCATION anyInArray(CN)
        )
    )
)
```

定义：

$$
R=[DEVICE\_REGION\_CODE\in\{CH\}]
$$

$$
B=[COUNTRY\_BILLING\in\{CN\}]
$$

$$
L=[COUNTRY\_LOCATION\in\{CN\}]
$$

得到：

$$
E_{\mathrm{FoundationRegion}}
=\neg\left(R\lor(B\land L)\right)
$$

该表达式包含两条区域判断分支：设备区域匹配，以及账单国家和当前位置的联合匹配。Policy 原文位于 `./logs/OSEligibility/state.plist` 的 `OS_ELIGIBILITY_STATE_DUMP_DOMAINS["FOUNDATION_MODELS"]`；相应求值结果位于 `OS_ELIGIBILITY_STATE_DUMP_LAST_ANSWERS["FOUNDATION_MODELS"]`。

**FOUNDATION_MODELS 区域资格链路**

```mermaid
flowchart TD
    A["FOUNDATION_MODELS"] --> R{"DEVICE_REGION_CODE ∈ CH?"}
    R -->|Yes| F["区域条件不通过"]
    R -->|No| B{"COUNTRY_BILLING ∈ CN?"}
    B -->|No| OK["区域条件通过"]
    B -->|Yes| L{"COUNTRY_LOCATION ∈ CN?"}
    L -->|Yes| F
    L -->|No| OK
```

---

#### 12.6.3 OSEligibility 区域条件的实机求值

本次 `FOUNDATION_MODELS` 策略记录：

```text
NotPolicy(
    OrPolicy(
        DEVICE_REGION_CODE inArray(CH),
        AndPolicy(
            COUNTRY_BILLING inArray(CN),
            COUNTRY_LOCATION anyInArray(CN)
        )
    )
)
```

定义：

$$
R=[DEVICE\_REGION\_CODE\in\{CH\}],\quad
B=[COUNTRY\_BILLING\in\{CN\}],\quad
L=[COUNTRY\_LOCATION\in\{CN\}]
$$

区域门为：

$$
E_{\mathrm{Region}}=\neg\left(R\lor(B\land L)\right)
$$

输入 `DEVICE_REGION_CODE=ZA`、`COUNTRY_BILLING=US`、`COUNTRY_LOCATION=CN`，得到：

$$
R=0,\quad B=0,\quad L=1,
\qquad
E_{\mathrm{Region}}=\neg\left(0\lor(0\land1)\right)=1
$$

该计算与研究设备的资格快照相符：`FOUNDATION_MODELS`、`GREYMATTER`、`AMERICIUM`、`SIRI_MODE` 均返回 `ELIGIBLE`。其中 `GREYMATTER`、`AMERICIUM` 和 `SIRI_MODE` 由各自完整 Policy 树计算。

`SIRI_MODE` 的条件记录包括：

```text
COUNTRY_LOCATION   = NOT_ELIGIBLE
COUNTRY_BILLING    = ELIGIBLE
DEVICE_REGION_CODE = ELIGIBLE
Final Answer       = ELIGIBLE
```

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
