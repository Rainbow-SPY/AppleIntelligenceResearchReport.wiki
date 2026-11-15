# Siri AI 与 App Intents

### 7.2 Siri AI 的执行结构

Siri AI 的研究对象包括语音识别、对话管理、上下文获取、应用操作、模型推理及语音输出。[^4][^19][^20]

**Siri AI 处理链路**

```mermaid
flowchart TD
    A["用户输入"] --> B{"输入类型"}
    B -->|Voice| C["ASR 语音识别"]
    B -->|Text| D["文本输入"]

    C --> E["Siri Conversation"]
    D --> E

    E --> F{"请求类型"}

    F -->|Knowledge| G["知识与模型回答"]
    F -->|Personal Context| H["个人上下文索引"]
    F -->|Onscreen| I["屏幕上下文"]
    F -->|App Action| J["App Intents"]

    G --> K["模型执行"]
    H --> K
    I --> K
    J --> K

    K --> L{"输出类型"}
    L -->|Text| M["文本输出"]
    L -->|Voice| N["TTS 语音合成"]
```

ASR（Automatic Speech Recognition，自动语音识别）将语音转换为文本；TTS（Text-to-Speech，文本转语音）则负责将最终输出转换为语音。

对于 App Intents，Siri 需要将自然语言请求映射到应用提供的操作接口，并执行相应的参数及权限检查。[^19]

---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^4]: [How to get Siri AI — Apple Support](https://support.apple.com/en-us/127893)
[^19]: [App Intents — Apple Developer Documentation](https://developer.apple.com/documentation/appintents)
[^20]: [Apple Intelligence and Siri AI — Apple Developer Documentation](https://developer.apple.com/documentation/appintents/apple-intelligence-and-siri-ai)
