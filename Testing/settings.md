> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Settings — Profile, Voice, Navigation

---

## 9.1 Opening Settings

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.1.1 | Tap **Settings** icon in server rail. | Responsive dialog. Wide (≥500 px): sidebar (220 px) + content. Narrow (<500 px): top tab bar (Profile \| Voice) with active underline. |

## 9.2 Profile Section

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.2.1 | View identity card. | `CircleAvatar` (28 px, network or initials), **display name** (bold), **username#discriminator** below. |
| 9.2.2 | Edit **Display Name** (max 32 chars). | `TextField`, hint "Display name". |
| 9.2.3 | Tap **Save**. | Spinner on button; both buttons disabled. Success: green message. Failure: red error. |
| 9.2.4 | Tap **Reset**. | Reverts to current user's display name. |
| 9.2.5 | Verify persistence. | Close and re-open settings. Saved name still shown. |

## 9.3 Voice Section

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.3.1 | Navigate to **Voice** section. | Items: **Output Volume**, **Noise Suppression**, **Echo Cancellation**, **Auto Gain Control**. |
| 9.3.2 | Drag **Output Volume** slider. | Percentage label updates in real-time (`${round(vol*100)}%`). Volume icons flank slider. |
| 9.3.3 | Toggle **Noise Suppression**. | Setting changes. Disclaimer: "Voice processing options take effect the next time you join a channel." |
| 9.3.4 | Toggle **Echo Cancellation**. | Same. |
| 9.3.5 | Toggle **Auto Gain Control**. | Same. |
| 9.3.6 | Close and re-open. | All voice settings persist. |

## 9.4 Navigation

| Step | Action | Expected Result |
|------|--------|----------------|
| 9.4.1 | Wide: tap **Profile** in sidebar. | Profile section shown. |
| 9.4.2 | Wide: tap **Voice**. | Voice section shown. |
| 9.4.3 | Narrow: tap **Profile** tab. | Active underline → Profile. |
| 9.4.4 | Narrow: tap **Voice** tab. | Active underline → Voice. |
| 9.4.5 | Tap **ESC** close / click outside. | Dialog closes. |

