> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Manual Test Plan — Fluttering Ermine

> Flutter client for Stoatchat (Revolt-compatible).  
> Covers all implemented UI surfaces.

---

## Quick Start

```bash
cd fluttering_ermine
flutter run -d <device-id>
```

Log in with valid credentials. For multi-user tests, use **two browser/device tabs** with different accounts.

---

## Feature Areas

| # | Area | File | Covers |
|---|------|------|--------|
| 1 | **Login & Auth** | [`login.md`](login.md) | Login form, error states, session persistence, logout |
| 2 | **Navigation** | [`navigation.md`](navigation.md) | Home screen layout, server rail, channel panel, responsive shell |
| 3 | **Messaging** | [`messaging.md`](messaging.md) | Message list, bubbles, context menu, edit, delete, reactions |
| 4 | **Reply & Attachments** | [`reply-attachments.md`](reply-attachments.md) | Reply flow, file upload, image viewer |
| 5 | **Composer** | [`composer.md`](composer.md) | Message input, typing indicators, mention autocomplete |
| 6 | **Unread Tracking** | [`unread.md`](unread.md) | Channel unread dots, mention badges, mark as read, server dots |
| 7 | **Voice** | [`voice.md`](voice.md) | Join/leave, mute, screen share, video grid, errors, DeepFilter noise suppression, audio input device, integration tests |
| 8 | **Social** | [`social.md`](social.md) | Member panel, member profiles, invite links |
| 9 | **Settings** | [`settings.md`](settings.md) | Profile section (identity, presence, bio, avatar, banner), server nickname, voice settings (output volume, audio input device, noise suppression, echo cancellation, AGC, DeepFilterNet), navigation, WebSocket live updates |
| 10 | **Responsive & Edge Cases** | [`responsive-edge-cases.md`](responsive-edge-cases.md) | Layout breakpoints, loading/empty/error states, reconnection |

---

## Environment

| Setting | Value |
|---------|-------|
| **Server** | Stoatchat, local instance or a live |
| **API Base** | Set during login (`AuthState.apiBase`) |
| **WebSocket** | `wss://<apiBase>/` |
| **Autumn (files)** | `AuthState.autumnBase` |
| **LiveKit (voice)** | Per-server configuration |

## Reporting Issues

Include:
- **Test step reference** (e.g. `messaging.md §3.2`)
- **Actual vs expected result**
- **Screenshot / recording** if visual
- **Device / OS / window size**
- **Flutter logs** (`flutter logs`)
- **Server logs**
