# 研究概览

## 引言

### 1.1 研究背景

Apple Intelligence 是苹果在操作系统中集成的生成式人工智能能力体系，涵盖 Siri AI、文本生成、图像生成、照片编辑、智能搜索、通知理解及应用内智能操作。

其运行过程涉及设备本地计算、系统资格判断、资源部署以及部分云端推理。苹果通过 Private Cloud Compute（私有云计算，PCC）处理部分计算密集型请求[^2]，并对依赖服务器端模型的功能设置使用条件和额度。[^3][^4][^5]

对于中国大陆销售设备，设备本身的计算能力、系统报告的资格状态、不同地区信息和实际功能执行结果构成了本研究的核心对象。

本研究采用实际运行记录与原始系统数据相互验证的方法，重点解释三个问题：**系统依据什么判断功能资格、具体功能由哪些组件提供、实际执行失败发生在哪个阶段。**

### 1.2 研究目标

本文建立四个相互关联的研究体系：

| 研究体系 | 核心问题 | 研究成果 |
|---|---|---|
| sysdiagnose 数据解析 | 数据存在哪里、采用什么格式、如何还原明文 | 目录、字段和编码索引 |
| 系统资格机制 | 设备、账户、地区、语言如何参与资格判断 | Eligibility Policy 逻辑模型 |
| Apple Intelligence 执行体系 | 功能如何关联模型、服务、PCC 和额度 | 六层可用性判定模型 |
| 实机证据分析 | 已启用功能与执行异常如何解释 | 多源证据关联与故障分类 |

### 1.3 研究设计与证据分级

本研究的实机资料包括 2026 年 11 月采集的基础 sysdiagnose、11 月 13 日的 Photos PCC 专项状态快照、两次 MobileGestalt 缓存导出及配套的功能操作记录。所有系统诊断路径在下文统一以**解压后的 sysdiagnose 根目录 `./`** 为基准；设备单独导出的配置和恢复日志在相应章节注明。

研究者通过设备识别及恢复日志核对 `ProductType = iPhone16,2`、系统版本 `iOS 27.3` 与 Build `24C5037i`；从实际操作中记录 Siri AI、图像生成、照片编辑及网络条件变化带来的功能表现。2026 年 11 月 13 日的专项状态快照用于对照片编辑相关资格和资源状态进行交叉复核。

技术解释采用 Apple 官方文档及公开的文件格式研究，并在相应论述处设置参考文献脚注。实机统计、功能结果和私有字段则在正文表格与附录中给出可检索的相对路径和原始键名。

本文使用以下证据分级：

| 证据级别 | 定义 |
|---|---|
| A：原始执行证据 | 解码日志中的请求类型、返回结果、错误代码及时间 |
| B：结构化系统状态 | OSEligibility、GEAvailability、ModelManager 等原始快照 |
| C：设备操作证据 | 实际功能操作成功或失败、系统显示状态 |
| D：技术推断 | 由多个证据源交叉关联得到的机制解释 |

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^2]: [Expanding Private Cloud Compute — Apple Security Research](https://security.apple.com/blog/expanding-pcc/)
[^3]: [开始使用新一代 Apple Intelligence — 官方 Apple 支持（中国）](https://support.apple.com/zh-cn/121115)
[^4]: [How to get Siri AI — Apple Support](https://support.apple.com/en-us/127893)
[^5]: [Private Cloud Compute: A New Frontier for AI Privacy in the Cloud — Apple Security Research](https://security.apple.com/blog/private-cloud-compute/)
