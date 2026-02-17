---
summary: 语音对话支持概览：功能和支持的设备
read_when:
  - 了解语音对话功能
  - 选择使用哪个设备进行语音功能
title: 语音对话
x-i18n:
  generated_at: "2026-02-17T14:09:00Z"
  model: manual
  provider: manual
  source_hash: manual
  source_path: voice-conversations.md
  workflow: manual
---

# 语音对话

OpenClaw 通过两个主要功能支持语音对话：用于连续对话的 **Talk 模式**和用于免提激活的**语音唤醒**。

## 语音功能

### Talk 模式

Talk 模式支持与助手进行连续的语音对话：

1. **监听** - 麦克风捕获您的语音
2. **转录** - 语音转换为文本
3. **处理** - 文本发送到 AI 模型
4. **响应** - AI 响应通过 ElevenLabs TTS 朗读

**主要功能：**
- 连续对话循环
- 实时语音合成流式传输
- 语音中断（您可以在助手朗读时打断）
- 动画悬浮窗视觉反馈
- 自动暂停检测以发送消息

详细配置请参阅 [Talk 模式](/nodes/talk)。

### 语音唤醒

语音唤醒允许使用唤醒词进行免提激活：

- **默认唤醒词**："openclaw"、"claude"、"computer"
- **可自定义**：设置您自己的唤醒词
- **全局同步**：唤醒词由 Gateway 网关管理并跨所有设备同步
- **本地控制**：每个设备可以独立启用/禁用语音唤醒

配置详情请参阅[语音唤醒](/nodes/voicewake)。

## 支持的设备

语音对话功能在多个平台上可用，具有不同的功能：

### macOS

macOS 应用提供**完全支持**：

- ✅ 带可视悬浮窗的 Talk 模式
- ✅ 带可自定义触发词的语音唤醒
- ✅ 按键通话热键支持
- ✅ ElevenLabs 流式 TTS
- ✅ 语音中断
- ✅ 菜单栏控制

**要求：**
- 麦克风权限
- 语音识别权限
- 已安装 macOS 应用

**文档：**
- [macOS 应用](/platforms/macos)
- [语音悬浮窗](/platforms/mac/voice-overlay)
- [语音唤醒（macOS）](/platforms/mac/voicewake)

### iOS

iOS 应用提供**完全支持**：

- ✅ Talk 模式
- ✅ 语音唤醒
- ✅ ElevenLabs 流式 TTS
- ✅ 后台音频（尽力而为）

**要求：**
- Gateway 网关在另一台设备上运行
- 麦克风权限
- 语音识别权限
- iOS 应用与 Gateway 网关配对

**文档：**
- [iOS 应用](/platforms/ios)

**注意：** iOS 可能会暂停后台音频。当应用在前台时，语音功能效果最佳。

### Android

Android 应用提供**完全支持**：

- ✅ Talk 模式
- ✅ 带可自定义触发词的语音唤醒
- ✅ ElevenLabs 流式 TTS
- ✅ 低延迟音频（pcm_24000）
- ✅ 前台服务以保持持久连接

**要求：**
- Gateway 网关在另一台设备上运行
- 麦克风权限
- Android 应用与 Gateway 网关配对

**文档：**
- [Android 应用](/platforms/android)

### 语音通话插件

对于传统电话呼叫，**voice-call** 扩展提供：

- 通过 Twilio/Plivo/Telnyx 集成电话呼叫
- 电话上的实时对话
- 用于电话呼叫的 OpenAI TTS

详情请参阅[语音通话插件](/plugins/voice-call)。

## 配置

### Talk 模式配置

在 `~/.openclaw/openclaw.json` 中配置 Talk 模式：

```json5
{
  talk: {
    voiceId: "elevenlabs_voice_id",
    modelId: "eleven_v3",
    outputFormat: "mp3_44100_128",
    apiKey: "elevenlabs_api_key",
    interruptOnSpeech: true,
  },
}
```

### 语音唤醒配置

唤醒词存储在 `~/.openclaw/settings/voicewake.json`：

```json
{
  "triggers": ["openclaw", "claude", "computer"],
  "updatedAtMs": 1730000000000
}
```

通过以下方式编辑唤醒词：
- macOS 应用设置 → 语音唤醒
- iOS 应用设置 → 唤醒词
- Android 应用设置 → 唤醒词
- CLI：`openclaw config set voicewake.triggers '["词1","词2"]'`

## 文本转语音（TTS）

语音对话使用 **ElevenLabs** 实现高质量流式 TTS：

- **流式播放**：低延迟增量音频
- **语音选择**：从 ElevenLabs 语音库中选择
- **语音指令**：助手可以在对话中更换语音
- **平台优化**：为 macOS/iOS/Android 提供不同的音频格式

TTS 提供商设置和配置请参阅 [TTS 文档](/tts)。

## 语音识别

- macOS 和 iOS 上的**设备端识别**（Apple 的语音识别）
- 带部分结果的**实时转录**
- 用于自动发送消息的**静音检测**
- 受支持平台上的**后台处理**

## 常见使用场景

### 免提助手（macOS）

1. 在 macOS 应用中启用语音唤醒
2. 说出唤醒词："Hey OpenClaw"
3. 说出您的问题或命令
4. 助手用语音响应

### 连续对话（所有平台）

1. 启用 Talk 模式
2. 助手持续监听
3. 自然地说话并带有停顿
4. 助手响应每条消息
5. 随时通过说话中断

### 按键通话（macOS）

1. 在语音唤醒设置中设置热键
2. 按住热键并说话
3. 释放以发送
4. 助手响应

## 故障排除

### 语音唤醒未触发

- 检查麦克风权限
- 验证唤醒词已配置
- 确保语音唤醒已启用
- 检查麦克风输入电平
- 查看日志：`openclaw gateway logs` 或 macOS 统一日志

### Talk 模式不工作

- 验证 ElevenLabs API 密钥已设置
- 检查 `talk.apiKey` 配置
- 确保已授予麦克风权限
- 单独测试 TTS：`openclaw tts test`

### 识别质量差

- 使用外部麦克风以获得更好的音频
- 减少背景噪音
- 清晰地说话并带有停顿
- 如果可用，调整静音检测阈值

### 后台音频问题（iOS）

- 保持应用在前台以获得最佳结果
- iOS 可能会暂停后台音频
- 使用通知或应用切换以恢复

## 相关文档

- [Talk 模式](/nodes/talk) - 详细的 Talk 模式配置
- [语音唤醒](/nodes/voicewake) - 唤醒词同步
- [TTS](/tts) - 文本转语音提供商和设置
- [Deepgram](/providers/deepgram) - 替代 STT 提供商
- [语音通话插件](/plugins/voice-call) - 电话呼叫集成
