# 实机测试结果与研究结论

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

---

### 12.7 综合研究结论：地区配置的作用范围与运行时限制

1. **设备配置层：** MobileGestalt 记录境外区域代码；美国地区 Apple Account、台湾系统区域、繁体中文语言及香港 IP 出口构成研究中的可配置环境。
2. **国家位置层：** countryd 的定位、服务基站、Wi-Fi 与综合估计均报告 `CN`，历史估计同样报告 `CN`。
3. **系统资格层：** 核心 Apple Intelligence 资格域返回 `ELIGIBLE`，相关 Policy 中的区域与账户组合条件得到满足。
4. **功能运行层：** Siri AI、Image Playground、Genmoji 和部分 Photos 功能存在成功执行记录；Extend、Reframe 在 PCC 图像处理链路中返回区域拒绝。
5. **待定位的机制：** PCC 实际采用的区域输入及服务端规则，需要继续围绕 countryd 位置估计、请求时间和原始硬件销售身份开展关联分析。

上述实测结果构成本文关于设备区域配置、当前国家识别与实际功能执行关系的核心发现。

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]
