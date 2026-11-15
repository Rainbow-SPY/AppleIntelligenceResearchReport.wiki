# plist / NSKeyedArchiver / JSON 数据格式

## 原始数据编码与反序列化方法

### 3.1 Property List：系统配置数据的基本载体

Property List（属性列表，简称 plist）是 Apple 平台保存结构化数据的常见格式，其基本数据类型包括 Dictionary（字典）、Array（数组）、String（字符串）、Integer（整数）、Real（浮点数）、Boolean（布尔值）、Date（日期）和 Data（二进制数据）。[^8][^9]

plist 主要存在 XML 与 Binary 两种编码形式。二者可以表达相同的数据层级，但内部存储方式不同。[^8][^10]

**plist 格式识别方法**[^8][^11]

| 编码形式 | 文件头特征 | 解析方法 |
|---|---|---|
| XML plist | `<?xml`、`<plist>` | XML DOM、递归对象转换 |
| Binary plist | `bplist00` | 对象表、偏移表、引用索引 |
| Keyed Archive | plist 内包含 `$archiver` | 解析 UID 引用及对象关系 |

Binary plist 的基本组织如下：

```text
┌─────────────────────────────┐
│ Header: bplist00            │
├─────────────────────────────┤
│ Object Table                │
│ 对象内容、类型和引用          │
├─────────────────────────────┤
│ Offset Table                │
│ 各对象在文件中的位置          │
├─────────────────────────────┤
│ Trailer: 32 Bytes           │
│ 对象数量、索引长度和根对象     │
└─────────────────────────────┘
```

**Binary plist Trailer 字段**[^9]

| Trailer 相对偏移 | 长度 | 数据内容 |
|---|---|---|
| `0x06` | 1 Byte | `offsetIntSize` |
| `0x07` | 1 Byte | `objectRefSize` |
| `0x08–0x0F` | 8 Bytes | `numObjects` |
| `0x10–0x17` | 8 Bytes | `topObject` |
| `0x18–0x1F` | 8 Bytes | `offsetTableOffset` |

整数采用 Big Endian（大端字节序）表示。解析器首先读取 Trailer，再利用 Offset Table 定位对象，并根据 Object Table 内的类型信息完成递归还原。

### 3.2 NSKeyedArchiver：对象引用的还原

NSKeyedArchiver 是 Apple Foundation 框架提供的键控对象归档机制，用于保存具有引用关系的对象图，而不仅是简单的字典嵌套。[^11][^12][^10]

研究样本中的 `countryCodeCache.plist` 使用此机制。

其主要结构为：

```text
$archiver
$version
$top
$objects
```

例如：

```text
$top.root = UID(1)

$objects[1] = {
    LocalCountryEstimatesLocation: UID(2),
    LocalCountryEstimatesServingCell: UID(9),
    LocalCountryEstimatesWiFiAPs: UID(12),
    LocalCountryEstimatesGeoIP: UID(15),
    CombinedEstimate: UID(19)
}
```

此时 `UID(2)` 并非国家估计对象本身，而是对 `$objects[2]` 的引用。解析器需要继续访问该对象，再根据 `NS.objects`、`NS.keys` 和 `$class` 还原原有数据结构。

**NSKeyedArchiver 对象还原流程**[^12]

```mermaid
flowchart TD
    A["读取 Binary plist"] --> B["获取 $archiver 与 $top"]
    B --> C["读取 $top.root"]
    C --> D["取得 UID 索引"]
    D --> E["访问 $objects[index]"]
    E --> F{"对象结构"}

    F -->|NSDictionary| G["读取 NS.keys 与 NS.objects"]
    F -->|NSArray| H["读取 NS.objects"]
    F -->|NSDate| I["读取 NS.time"]
    F -->|普通对象| J["读取对象属性及 $class"]

    G --> K["递归解析 UID"]
    H --> K
    J --> K

    I --> L["转换日期"]
    K --> M["还原对象图"]
    L --> M
    M --> N["输出结构化 JSON"]
```

这一过程的技术重点是**对象身份、引用关系、数组顺序和类信息的恢复**。Apple 的归档规范对这些机制具有明确说明。[^10]

### 3.3 其他数据格式

**常见诊断文件解析方式**[^8][^13][^14]

| 数据类型 | 文件特征 | 处理方式 |
|---|---|---|
| JSON | 完整 `{}` 或 `[]` 结构 | JSON 反序列化 |
| JSONL | 每行一个 JSON 对象 | 逐行流式解析 |
| `.ips` | JSON 元数据和独立正文 | 分段解析 |
| `.lite_diag` | 部分样本为 `bplist00` | Binary plist 解析 |
| Trial 文本 | 缩进式 Policy / Factor 记录 | 按缩进恢复层级 |
| ModelCatalog 文本 | `Availability for ...` | 按资源标题分段 |
| MobileAsset 历史 | 时间戳与 `key=value` | 逐行键值解析 |
| `.tracev3` | Apple Unified Logging 二进制结构 | 日志块、字符串表与时间同步联合解析 |

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^8]: [Property list — Apple Developer Archive](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/PropertyList.html)
[^9]: [libplist — libimobiledevice](https://github.com/libimobiledevice/libplist)
[^10]: [Archives and Serializations Programming Guide — Apple Developer Archive](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Archiving/Archiving.html)
[^11]: [NSKeyedArchiver — Apple Developer Documentation](https://developer.apple.com/documentation/foundation/nskeyedarchiver)
[^12]: [NSKeyedUnarchiver — Apple Developer Documentation](https://developer.apple.com/documentation/foundation/nskeyedunarchiver)
[^13]: [Viewing Log Messages — Apple Developer Documentation](https://developer.apple.com/documentation/os/viewing-log-messages)
[^14]: [Identifying high-memory use with jetsam event reports — Apple Developer Documentation](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports)
