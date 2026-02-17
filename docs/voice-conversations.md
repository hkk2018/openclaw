---
summary: "Overview of voice conversation support: features and supported devices"
read_when:
  - Understanding voice conversation capabilities
  - Choosing which device to use for voice features
title: "Voice Conversations"
---

# Voice Conversations

OpenClaw supports voice conversations through two main features: **Talk Mode** for continuous conversations and **Voice Wake** for hands-free activation.

## Voice Features

### Talk Mode

Talk mode enables continuous voice conversations with the assistant:

1. **Listen** - Microphone captures your speech
2. **Transcribe** - Speech is converted to text
3. **Process** - Text is sent to the AI model
4. **Respond** - AI response is spoken back using ElevenLabs TTS

**Key capabilities:**
- Continuous conversation loop
- Real-time voice synthesis streaming
- Interrupt on speech (you can interrupt while assistant is speaking)
- Visual feedback with animated overlay
- Automatic pause detection for sending messages

See [Talk Mode](/nodes/talk) for detailed configuration.

### Voice Wake

Voice wake allows hands-free activation using wake words:

- **Default wake words**: "openclaw", "claude", "computer"
- **Customizable**: Set your own wake words
- **Global sync**: Wake words are managed by the Gateway and sync across all devices
- **Local control**: Each device can enable/disable voice wake independently

See [Voice Wake](/nodes/voicewake) for configuration details.

## Supported Devices

Voice conversation features are available on multiple platforms with different capabilities:

### macOS

**Full support** via the macOS app:

- ✅ Talk mode with visual overlay
- ✅ Voice wake with customizable triggers
- ✅ Push-to-talk hotkey support
- ✅ ElevenLabs streaming TTS
- ✅ Interrupt on speech
- ✅ Menu bar controls

**Requirements:**
- Microphone permission
- Speech Recognition permission
- macOS app installed

**Documentation:**
- [macOS App](/platforms/macos)
- [Voice Overlay](/platforms/mac/voice-overlay)
- [Voice Wake (macOS)](/platforms/mac/voicewake)

### iOS

**Full support** via the iOS app:

- ✅ Talk mode
- ✅ Voice wake
- ✅ ElevenLabs streaming TTS
- ✅ Background audio (best-effort)

**Requirements:**
- Gateway running on another device
- Microphone permission
- Speech Recognition permission
- iOS app paired with Gateway

**Documentation:**
- [iOS App](/platforms/ios)

**Note:** iOS may suspend background audio. Voice features work best when the app is in the foreground.

### Android

**Full support** via the Android app:

- ✅ Talk mode
- ✅ Voice wake with customizable triggers
- ✅ ElevenLabs streaming TTS
- ✅ Low-latency audio (pcm_24000)
- ✅ Foreground service for persistent connection

**Requirements:**
- Gateway running on another device
- Microphone permission
- Android app paired with Gateway

**Documentation:**
- [Android App](/platforms/android)

### Voice Call Plugin

For traditional phone calls, the **voice-call** extension provides:

- Phone call integration via Twilio/Plivo/Telnyx
- Real-time conversation over phone
- OpenAI TTS for phone calls

See [Voice Call Plugin](/plugins/voice-call) for details.

## Configuration

### Talk Mode Configuration

Configure Talk mode in `~/.openclaw/openclaw.json`:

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

### Voice Wake Configuration

Wake words are stored at `~/.openclaw/settings/voicewake.json`:

```json
{
  "triggers": ["openclaw", "claude", "computer"],
  "updatedAtMs": 1730000000000
}
```

Edit wake words via:
- macOS app Settings → Voice Wake
- iOS app Settings → Wake Words
- Android app Settings → Wake Words
- CLI: `openclaw config set voicewake.triggers '["word1","word2"]'`

## Text-to-Speech (TTS)

Voice conversations use **ElevenLabs** for high-quality streaming TTS:

- **Streaming playback**: Low-latency incremental audio
- **Voice selection**: Choose from ElevenLabs voice library
- **Voice directives**: Assistant can change voice mid-conversation
- **Platform-optimized**: Different audio formats for macOS/iOS/Android

See [TTS Documentation](/tts) for provider setup and configuration.

## Speech Recognition

- **On-device recognition** on macOS and iOS (Apple's Speech Recognition)
- **Real-time transcription** with partial results
- **Silence detection** for automatic message sending
- **Background processing** on supported platforms

## Common Use Cases

### Hands-Free Assistant (macOS)

1. Enable Voice Wake in macOS app
2. Say wake word: "Hey OpenClaw"
3. Speak your question or command
4. Assistant responds with voice

### Continuous Conversation (All Platforms)

1. Enable Talk mode
2. Assistant listens continuously
3. Speak naturally with pauses
4. Assistant responds to each message
5. Interrupt anytime by speaking

### Push-to-Talk (macOS)

1. Set hotkey in Voice Wake settings
2. Hold hotkey and speak
3. Release to send
4. Assistant responds

## Troubleshooting

### Voice wake not triggering

- Check microphone permission
- Verify wake words are configured
- Ensure Voice Wake is enabled
- Check microphone input level
- Review logs: `openclaw gateway logs` or macOS unified logs

### Talk mode not working

- Verify ElevenLabs API key is set
- Check `talk.apiKey` configuration
- Ensure microphone permission granted
- Test TTS separately: `openclaw tts test`

### Poor recognition quality

- Use external microphone for better audio
- Reduce background noise
- Speak clearly with pauses
- Adjust silence detection threshold if available

### Background audio issues (iOS)

- Keep app in foreground for best results
- iOS may suspend background audio
- Use notification or app switch to resume

## Related Documentation

- [Talk Mode](/nodes/talk) - Detailed Talk mode configuration
- [Voice Wake](/nodes/voicewake) - Wake word synchronization
- [TTS](/tts) - Text-to-speech providers and setup
- [Deepgram](/providers/deepgram) - Alternative STT provider
- [Voice Call Plugin](/plugins/voice-call) - Phone call integration
