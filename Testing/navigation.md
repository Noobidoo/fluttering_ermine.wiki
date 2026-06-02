> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Navigation — Home Screen, Server Rail, Channel Panel

---

## 2.1 Home Screen Layout

### Wide Layout (≥800 px)

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.1.1 | Resize to ≥800 px wide. | `Row` with 4 columns: **Server Rail** (68 px) \| **Channel Panel** (230 px) \| **Chat Panel** (flex) \| **Member Panel** (280 px, server only). |
| 2.1.2 | Server Rail. | Leftmost 68 px, `#0D0D0F`. |
| 2.1.3 | Channel Panel. | 230 px, `#141418`. |
| 2.1.4 | Member Panel. | Rightmost 280 px — only when a **server** is selected (not DM view). |

### Narrow Layout (<800 px)

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.1.5 | Resize to <800 px. | `Scaffold` with `AppBar`. Rail + Channel Panel inside a **Drawer**. Member Panel hidden. |
| 2.1.6 | Tap hamburger menu. | Drawer slides from left. |
| 2.1.7 | Select a channel from drawer. | Drawer closes; Chat Panel loads channel. |
| 2.1.8 | AppBar title. | Current channel name (or "Fluttering Ermine" if none). Logout `IconButton` in AppBar. |

### No Channel Selected

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.1.9 | No channel selected. | Centred placeholder: chat icon + **"Select a channel"** + "Pick a channel from the left to start chatting." |

## 2.2 Server Rail

### Server List

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.1 | Verify rail content. | All user's servers shown as vertical icons. |
| 2.2.2 | Hover over icon. | **Tooltip** with server name. |
| 2.2.3 | Tap a server. | Highlights (primary `#7F5AF0` bg, square `borderRadius:12`). Channel Panel updates. |
| 2.2.4 | Tap another server. | Previous deselects; new one selects. |
| 2.2.5 | Unselected icon style. | `#1E1E26` bg, circular `borderRadius:22`. |

### Direct Messages Button

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.6 | Tap **DM** icon (top, `Icons.message_rounded`). | `showDMs = true`. Channel Panel shows DM channels. Server selection cleared. |
| 2.2.7 | Tap a server after DM view. | Server selected; DM view exited. |

### Server Icon

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.8 | Server with icon. | `Image.network` loads. |
| 2.2.9 | Server with no icon / load failure. | Fallback: up to 2 initials on dark bg. |

### Unread Dot on Server

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.10 | Unread messages in server X. | **Green dot** (12×12) top-right on server X's rail icon. |
| 2.2.11 | Read all unread channels in server X. | Dot disappears. |
| 2.2.12 | Server X is currently selected. | Dot hidden (only on unselected servers). |

### Bottom Buttons

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.13 | Tap **Settings** (`Icons.settings_outlined`). | Opens [Settings dialog](settings.md). |
| 2.2.14 | Tap **Join Server** (green `Icons.add`). | Opens [Join dialog](#216-join-server-dialog). |
| 2.2.15 | Tap **Logout** (red `Icons.logout`). | Returns to [Login Screen](login.md). |

### Join Server Dialog

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.2.16 | Tap green **+** in rail. | `AlertDialog`: title, autofocused `TextField` for invite code, "Cancel" / "Join". |
| 2.2.17 | Enter valid code, tap **Join** /Enter. | `SnackBar`: "Joined server!". New server appears in rail. |
| 2.2.18 | Enter invalid code, tap **Join**. | `SnackBar`: "Failed to join: {error}". |
| 2.2.19 | Tap **Cancel**. | Dialog closes. |

## 2.3 Channel Panel

### Header

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.1 | Select a server. | Header: server name. |
| 2.3.2 | Switch to DM view. | Header: "Direct Messages". |
| 2.3.3 | Server selected. | Invite button (`person_add_alt_1`) visible in header. |
| 2.3.4 | Tap invite button. | Opens [Invite dialog](social.md#62-invite-links). |

### Channel List

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.5 | Select server with channels. | All channels listed. |
| 2.3.6 | Scroll list. | Vertical scroll. |
| 2.3.7 | Tap text channel. | Selected. Chat Panel loads messages. |
| 2.3.8 | Tap voice channel. | Selected. Chat Panel shows [voice controls](voice.md). |
| 2.3.9 | Server with no channels. | "No channels" centred. |

### Channel Tile

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.10 | Text channel tile. | `tag` icon + name + optional unread/mention indicators. |
| 2.3.11 | DM tile. | `person` icon + other user's name. |
| 2.3.12 | Group DM tile. | `group` icon. |
| 2.3.13 | Saved Messages tile. | `bookmark` icon. |
| 2.3.14 | **Selected** tile. | `#7F5AF0` at 20% opacity bg, white text, primary icon. |
| 2.3.15 | **Unselected** tile. | Dark bg, `white60` text, muted icon. |
| 2.3.16 | **Unread** tile. | **Bold** white text (see [unread.md](unread.md)). |

### Voice Participant Sub-rows

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.17 | Join voice channel (User A). | Sub-rows below the voice channel tile for each participant. |
| 2.3.18 | User A sees themselves. | "(you)" suffix. |
| 2.3.19 | User B joins. | User A sees User B's row: avatar, mic icon, name. |
| 2.3.20 | User A mutes. | Red `mic_off` icon on User A's row. |
| 2.3.21 | User A speaks. | Speaking border/glow on avatar. |
| 2.3.22 | User B shares screen. | "Watch" pill button on User B's row. |
| 2.3.23 | User A taps **Watch**. | Button → "Hide". Remote video tile appears. |
| 2.3.24 | User A taps **Hide**. | Video tile removed. |

### User Bar

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.25 | Bottom of Channel Panel. | `CircleAvatar` (16 px) + user display name. |

### Voice Bar

| Step | Action | Expected Result |
|------|--------|----------------|
| 2.3.26 | Not in a voice channel. | Voice Bar hidden. |
| 2.3.27 | Join voice channel. | Voice Bar appears: green-tinted bg (`#1A3A2A`). |
| 2.3.28 | **Connecting** state. | `CircularProgressIndicator` + "Connecting to voice…". |
| 2.3.29 | **Connected** state. | Equalizer icon + "Voice Connected" + channel name. |
| 2.3.30 | Tap **mute/unmute** button. | Icon toggles `mic` ↔ `mic_off`. |
| 2.3.31 | Tap **leave** (red `call_end`). | Leaves voice; Voice Bar disappears. |

