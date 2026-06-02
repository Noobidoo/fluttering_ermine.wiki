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

