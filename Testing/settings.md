> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Settings — Profile, Voice, Navigation

---

## 9.1 Opening Settings

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.1.1 | Tap **Settings** icon in server rail. | Responsive dialog. Wide (≥500 px): sidebar (220 px) + content. Narrow (<500 px): top tab bar (Profile \| Voice) with active underline. |

## 9.2 Profile Section

### Identity Card

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.1 | View identity card. | `CircleAvatar` (28 px, network or initials), **display name** (bold), **username#discriminator** below. |
| 9.2.2 | Edit **Display Name** (max 32 chars). | `TextField`, hint "Display name". |
| 9.2.3 | Tap **Save**. | Spinner on button; both buttons disabled. Success: green message. Failure: red error. |
| 9.2.4 | Tap **Reset**. | Reverts to current user's display name. |
| 9.2.5 | Verify persistence. | Close and re-open settings. Saved name still shown. |

### Presence

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.6 | Tap presence dropdown. | Options: Online, Idle, Focus, Invisible. |
| 9.2.7 | Select **Idle**. | Presence dot on avatar turns orange/yellow. Persists after closing/reopening settings. |
| 9.2.8 | Select **Focus**. | Presence dot turns green (same as Online but distinct in list). |
| 9.2.9 | Select **Invisible**. | Presence dot turns gray. You appear offline to others. |
| 9.2.10 | Select **Online**. | Presence dot turns green. You appear online. |

### Status Text

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.11 | Type `"working on feature"` in status text field. | Text visible in the field. |
| 9.2.12 | Save changes / navigate away. | Status text appears below display name in the user bar (bottom of channel panel). |
| 9.2.13 | Clear the status text field and save. | Status text disappears from user bar. |
| 9.2.14 | Set status text to empty string. | Saved as absent (not empty) — no status pill shown anywhere. |

### Bio

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.15 | Write a bio in the bio textarea. | Text visible in the textarea. |
| 9.2.16 | Save changes. | Bio persists after closing/reopening settings. |
| 9.2.17 | Open profile sheet (tap your avatar in a message). | Bio text displayed below status in the profile sheet. |
| 9.2.18 | Clear bio text and save. | Bio removed. No bio shown on profile sheet. |

### Avatar

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.19 | Tap avatar area (identity card). | File picker opens (PNG/JPG). |
| 9.2.20 | Select a new image file. | Upload spinner appears. Avatar updates in settings, sidebar, messages, member list, and profile sheet. |
| 9.2.21 | Verify after restart. | Close and reopen settings. New avatar still shown. |

### Banner

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.22 | Tap banner area (below avatar in identity card). | File picker opens (PNG/JPG). |
| 9.2.23 | Select a new image file. | Upload spinner appears. Banner visible on your profile sheet (tap your avatar in a message). |
| 9.2.24 | Close and reopen profile sheet. | Banner still shown. |

## 9.3 Server Profile (Per-Server Nickname)

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.3.1 | Select a server you belong to. | **Server Profile** section visible in Settings (only when inside a server context). |
| 9.3.2 | Type a nickname in the **Nickname** field. | Text visible in the field. |
| 9.3.3 | Save changes. | Your display name in this server changes to the nickname (messages, member list). |
| 9.3.4 | Switch to a different server with no nickname set. | Your global username is shown in that server. |
| 9.3.5 | Return to the first server. | Nickname still shown. |
| 9.3.6 | Clear the nickname field and save. | Reverts to global username in that server. |

## 9.4 Voice Section — Output & Audio Input

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.4.1 | Navigate to **Voice** section. | Items: **Output Volume**, **Audio Input Device**, **Voice Processing** (Noise Suppression, Echo Cancellation, Auto Gain Control), **Neural Noise Suppression** (DeepFilterNet). |
| 9.4.2 | Drag **Output Volume** slider. | Percentage label updates in real-time (`${round(vol*100)}%`). Volume icons flank slider. |
| 9.4.3 | View **Audio Input Device** dropdown. | Lists all available audio input devices with labels. Shows loading spinner while enumerating. |
| 9.4.4 | Select a different audio input device. | Setting stored via `SharedPreferencesAsync` key `voice_selected_audio_input_id`. If currently in a voice call, mic is cycled off→on with new device. |
| 9.4.5 | Close and re-open settings. | Previously selected device still shown in dropdown. |
| 9.4.6 | No audio input devices found. | "No audio input devices found" placeholder text. |
| 9.4.7 | Toggle **Noise Suppression**. | Setting changes (persisted). Note: takes effect next time you join. |
| 9.4.8 | Toggle **Echo Cancellation**. | Same. |
| 9.4.9 | Toggle **Auto Gain Control**. | Same. |
| 9.4.10 | View **Neural Noise Suppression** section. | **DeepFilterNet** toggle card shown below Voice Processing. |
| 9.4.11 | DeepFilterNet is supported on this platform. | Toggle is fully interactive. Subtitle: "AI-powered real-time noise cancellation (replaces WebRTC NS)". |
| 9.4.12 | DeepFilterNet is NOT supported (no capi binary). | Toggle is greyed out (`Opacity 0.5` + `IgnorePointer`). Subtitle: "Not available — prebuilt binary not found for this platform". |
| 9.4.13 | Toggle DeepFilterNet on. | Setting persisted (`voice_deep_filter_enabled`). If currently in a voice call, processor activates immediately. |
| 9.4.14 | Toggle DeepFilterNet off. | Processor deactivated; falls back to standard WebRTC NS (if enabled) or no suppression. |
| 9.4.15 | Close and re-open. | All voice settings persist. |

## 9.5 Navigation

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.5.1 | Wide: tap **Profile** in sidebar. | Profile section shown. |
| 9.5.2 | Wide: tap **Voice**. | Voice section shown. |
| 9.5.3 | Narrow: tap **Profile** tab. | Active underline → Profile. |
| 9.5.4 | Narrow: tap **Voice** tab. | Active underline → Voice. |
| 9.5.5 | Tap **ESC** close / click outside. | Dialog closes. |

## 9.6 WebSocket — Profile Live Updates

> Verify with **two clients** logged into the same account (or ask a friend to observe).

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.6.1 | Client A changes presence to **Focus**. | Client B sees Client A's presence dot change within seconds (no manual refresh). |
| 9.6.2 | Client A sets status text to `"be right back"`. | Client B sees Client A's status text in the member list and profile sheet. |
| 9.6.3 | Client A updates their bio. | Client B opens Client A's profile sheet → new bio shown. |
| 9.6.4 | Client A changes their avatar. | Client B sees the new avatar on Client A's messages and member list tile. |

