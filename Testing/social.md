> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Social — Member Panel, Invite Links

---

## 8.1 Member Panel

### Panel States

| Step | Action | Expected Result |
|------|--------|----------------|
| 8.1.1 | Select a server (wide layout, ≥800 px). | Member Panel visible right (280 px). Header: "Members" + bottom border (48 px). |
| 8.1.2 | While loading. | Centred `CircularProgressIndicator`. |
| 8.1.3 | Server has members. | Scrollable list of `_MemberTile` widgets. |
| 8.1.4 | Server has no members. | "No members" centred. |
| 8.1.5 | Switch to DM view. | Member Panel **hidden** (no server context). |

### Member Tile

| Step | Action | Expected Result |
|------|--------|----------------|
| 8.1.6 | Look at a member tile. | **Avatar** (14 px `CircleAvatar`), **online indicator** (green dot = online, gray = offline, bottom-right of avatar), **display name** (nickname > displayName > userId). Online: white medium weight. Offline: `white54`. |
| 8.1.7 | Tap a member tile. | **Profile bottom sheet** opens. See [section 8.3](#83-user-profile-sheet) for full sheet content. |

## 8.2 Invite Links

### Create Invite

| Step | Action | Expected Result |
|------|--------|----------------|
| 8.2.1 | Select a server. | Invite button (`person_add_alt_1`) in [Channel Panel header](navigation.md#23-channel-panel). |
| 8.2.2 | Tap invite button. | `AlertDialog`: description + `SelectableText` invite code + "Close". |
| 8.2.3 | Select and copy code. | Copied to clipboard. |
| 8.2.4 | Tap **Close**. | Dialog closes. |
| 8.2.5 | Network error. | `SnackBar`: "Failed to create invite: {error}". |

### Join via Invite

See [`navigation.md §2.2.16–2.2.19`](navigation.md#join-server-dialog) (Join Server Dialog).

## 8.3 User Profile Sheet

> The profile sheet can be opened by tapping a user's avatar or username in a message, or by tapping a member tile in the member panel.

| Step | Action | Expected Result |
|------|--------|----------------|
| 8.3.1 | Tap any user's avatar in a message. | Bottom sheet slides up: dark bg (`#1E1E26`), rounded top corners (16 px), padded content. |
| 8.3.2 | Inspect sheet content. | **Banner** (if user has one, 120 px tall, `ClipRRect`), **Avatar** (32 px `CircleAvatar` with presence dot overlay bottom-right), **Display name** (18 pt bold, white), **`@username`** (white54), **Status text pill** (if set, rounded `#16161A` bg), **Bio** (if set, centred, white54). |
| 8.3.3 | User has presence Online. | Presence dot on avatar is green. |
| 8.3.4 | User has presence Idle. | Presence dot is orange/yellow. |
| 8.3.5 | User has presence Focus. | Presence dot is green. |
| 8.3.6 | User has presence Invisible. | Presence dot is gray. |
| 8.3.7 | User has no status text. | No pill shown — gap skipped. |
| 8.3.8 | User has no bio. | No bio text shown. |
| 8.3.9 | User has no banner. | No banner image shown — avatar sits at top. |
| 8.3.10 | Dismiss by swiping down. | Sheet slides down and closes cleanly. |
| 8.3.11 | Dismiss by tapping outside the sheet. | Sheet closes. |

