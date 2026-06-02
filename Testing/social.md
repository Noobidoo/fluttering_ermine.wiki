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
| 8.1.7 | Tap a member tile. | **Profile bottom sheet** (`showModalBottomSheet`, rounded top 16 px). Large avatar (32 px), display name (18 pt bold), `@username` (white54). |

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

