> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Voice Channels — Join, Mute, Screen Share, Video Grid

---

## 7.1 Joining a Voice Channel

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.1.1 | Select voice channel. | Chat panel shows [Voice Tabs](#72-voice-tabs). Voice view visible. |
| 7.1.2 | Not-joined state. | Single "Join Voice" `FilledButton` (green). |
| 7.1.3 | Tap **Join Voice**. | "Connecting…" state: `CircularProgressIndicator` + text. [Voice Bar](navigation.md#voice-bar) shows "Connecting to voice…". |
| 7.1.4 | Connection succeeds. | **Connected** state: Mute/Unmute, Share Screen, Leave buttons. Voice Bar: "Voice Connected" + channel name. |

## 7.2 Voice Tabs

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.2.1 | Select a voice channel. | `_VoiceTabBar` with **Voice** (volume_up) and **Chat** (tag) tabs. Active: primary 2 px bottom border, bold. Inactive: muted. |
| 7.2.2 | Tap **Chat** tab. | Message list + input shown. |
| 7.2.3 | Tap **Voice** tab. | Voice channel view shown. |
| 7.2.4 | Tap **split** button. | Both visible: voice 260 px + divider + message list. |
| 7.2.5 | Tap **maximize**. | Full-screen voice. Floating "Exit fullscreen" button. |

## 7.3 Connected Controls

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.3.1 | Tap **Mute**. | `mic_off` (red). Other users see muted. |
| 7.3.2 | Tap **Unmute**. | `mic` (green). |
| 7.3.3 | Tap **Leave**. | Returns to "Join Voice" state. Voice Bar disappears. |

## 7.4 Screen Sharing

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.4.1 | Tap **Share Screen**. | Mobile: starts immediately. Desktop: `ScreenSelectDialog` to choose source. |
| 7.4.2 | Select source, confirm. | Button → "Stop Sharing" (orange). Others see "Watch" on your participant row. |
| 7.4.3 | Tap **Stop Sharing**. | Screencast ends. |

## 7.5 Video Streams

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.5.1 | Remote user shares screen/camera. | `_VideoGrid` appears (top portion, flex:3). |
| 7.5.2 | 1 stream. | 1 column. |
| 7.5.3 | 2–4 streams. | 2 columns. |
| 7.5.4 | 5+ streams. | 3 columns. |
| 7.5.5 | Tile appearance. | 16:9, `ClipRRect` (8 px radius), gradient overlay + identity + camera icon. |

## 7.6 Voice Error

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.6.1 | Trigger connection error. | Red error text from `voice.voiceError` in Voice Channel View. |

## 7.7 DeepFilterNet Noise Suppression

> DeepFilterNet is an AI-powered real-time noise cancellation that replaces WebRTC's built-in noise suppression. Integrates via `deepfilter_livekit` plugin using `AudioCaptureOptions.processor`.

### Toggle Mid-Call

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.7.1 | Join a voice channel. | Connected state showing voice controls. |
| 7.7.2 | Tap **Neural noise suppression: off** button (or toggle in settings while connected). | Button label changes to "Neural noise suppression: initializing…" then "Neural noise suppression: on". Background noise visibly reduced. |
| 7.7.3 | Tap **Neural noise suppression: on** button. | Button reverts to "Neural noise suppression: off". Noise passes through unfiltered. |

### Initialization at Join

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.7.4 | Enable DeepFilter in Settings → Neural Noise Suppression → DeepFilterNet toggle. | Setting persisted (`voice_deep_filter_enabled` key). |
| 7.7.5 | Join a voice channel with DeepFilter enabled. | Processor initialized before mic is enabled. No crash. Noise is suppressed from the first audio frame. |
| 7.7.6 | Join a voice channel with DeepFilter disabled. | Standard WebRTC noise suppression used (or none). |
| 7.7.7 | Verify `isRealLibrary` flag. | `DeepFilterProcessor.isRealLibrary` is `true` if the native capi library (`deep_filter_lib.{dll,so,dylib}`) was loaded, `false` if running the pass-through stub. |
| 7.7.8 | Verify `isApmAttached` flag while processing. | `DeepFilterProcessor.isApmAttached` is `true` when the WebRTC APM capture hook is installed and actively processing frames. |

### DeepFilter + Mute Interaction

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.7.9 | Join voice with DeepFilter enabled, then mute. | Mic disabled via `setMicrophoneEnabled(false)`. DeepFilter processor paused. |
| 7.7.10 | Unmute. | Mic re-enabled via `setMicrophoneEnabled(true)` with `processor` option. DeepFilter resumes processing. |
| 7.7.11 | Toggle mute rapidly 3 times within 2 s. | No crash. Final mic state matches last toggle. DeepFilter follows final state. |

### DeepFilter + Audio Input Device Switch

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.7.12 | Join voice with DeepFilter enabled. Select a different audio input device from the Settings → Audio Input Device dropdown while connected. | Mic is disabled, then re-enabled with the new deviceId and DeepFilter processor. No crash. New device is active. |

## 7.8 Audio Input Device Selection

> Users can select their microphone from a dropdown in Settings. The selection is persisted and applied on next join or immediately while in a voice channel.

| Step | Action | Expected Result |
|------|--------|----------------|
| 7.8.1 | Open Settings → Voice section. | **Audio Input Device** section visible with a dropdown. |
| 7.8.2 | Dropdown shows all available audio input devices. | Loading spinner → list of device labels (or deviceId+fallback if label is empty). |
| 7.8.3 | Select a device from the dropdown while **not** in a voice channel. | Setting stored via `SharedPreferencesAsync` key `voice_selected_audio_input_id`. |
| 7.8.4 | Join a voice channel. | The selected device is used as `deviceId` in `AudioCaptureOptions`. |
| 7.8.5 | While in a voice channel, switch to a different device. | Mic is toggled off → on with new `deviceId`. New device active. |
| 7.8.6 | Close and reopen Settings. | Previously selected device shown. |
| 7.8.7 | No devices found. | "No audio input devices found" text shown. |

## 7.9 Integration Tests (Flutter Driver)

> Integration tests in `integration_test/` exercise voice + DeepFilter end-to-end using `flutter_driver`.

### Test Files

| File | Purpose |
|------|---------|
| `integration_test/voice_channel_test.dart` | Join a voice channel end-to-end: select voice channel → tap Join Voice → verify connected state. |
| `integration_test/voice_channel_mute_deepfilter_test.dart` | Toggle mute on/off, toggle DeepFilter on/off while in a voice channel. Uses tooltip-based selectors. |
| `integration_test/deepfilter_test.dart` | Widget-based integration test: native DeepFilter init on device, model loading, frame size query, voice join with DeepFilter does not crash (requires `VOICE_SERVER_ID`/`VOICE_CHANNEL_ID` env vars). |

### Running Integration Tests

```bash
# Flutter Driver (interaction-based)
flutter drive --driver=test_driver/integration_test.dart \
             --target=integration_test/voice_channel_test.dart

flutter drive --driver=test_driver/integration_test.dart \
             --target=integration_test/voice_channel_mute_deepfilter_test.dart

# Widget-based (requires device with model)
flutter test integration_test/deepfilter_test.dart
```

Test entry point: `lib/driver_main.dart` calls `enableFlutterDriverExtension()` and starts the app. The integration test waits for the `HomeScreen` widget to appear, then navigates to the voice channel.

### Flutter Driver Debug Tips

| Tool | Command |
|------|---------|
| Get widget tree | `flutter_driver` → `driver.getWidgetTree()` |
| Durable selectors | Identify by `text`, `type`, `tooltip`, or `ValueKey` (e.g., `ValueKey('channel_$channelId')`) |
| Wait for element | `driver.waitFor(find.byType('WidgetName'))` |

