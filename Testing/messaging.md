> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Messaging — Message List, Bubbles, Context Menu, Edit, Delete, Reactions

---

## 3.1 Message List

### Loading State

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.1.1 | Select channel with many messages. | Centred `CircularProgressIndicator`. |

### Error State

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.1.2 | Network error while loading. | Error icon + message + **"Retry"** `FilledButton`. |
| 3.1.3 | Tap **Retry**. | Loading retried. |

### Empty State

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.1.4 | Select brand-new channel. | "No messages yet" centred text. |

### Normal State

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.1.5 | Select channel with messages. | Reverse chronological order (newest bottom). |
| 3.1.6 | Scroll up. | Older messages load (reversed `ListView.builder` pagination). |
| 3.1.7 | Scroll to bottom. | Most recent messages visible. |
| 3.1.8 | Consecutive same-author messages. | **Grouped**: avatar + name hidden after first, only body shown. |

## 3.2 Message Bubble

### Full Bubble (First / Not Grouped)

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.2.1 | First message from an author. | **Avatar** (18 px `CircleAvatar`), **author name** (bold purple `#CBBDF7`), **timestamp** (formatted), content. |
| 3.2.2 | Hover over message (desktop). | **Hover action bar** appears above: Reply, React, Edit (own), More. 10% white overlay on bubble. |
| 3.2.3 | Move mouse away. | Hover bar disappears. |

### Grouped Bubble

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.2.4 | Consecutive same-author message. | Avatar + name hidden. Body only. Hover bar still appears. |

### Timestamp Format

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.2.5 | Message sent today. | "Today at HH:MM". |
| 3.2.6 | Message sent yesterday. | "Yesterday at HH:MM". |
| 3.2.7 | Older message. | "M/D/YYYY HH:MM". |

### Edited Indicator

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.2.8 | View edited message. | "(edited)" label visible. |

## 3.3 Message Context Menu

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.3.1 | **Right-click** / **long-press** your own message. | Menu: **Reply**, **React**, **Edit**, **Copy Text** (if content exists), **Delete** (divider-separated). |
| 3.3.2 | Right-click / long-press another user's message. | Menu: **Reply**, **React**, **Copy Text** (if content exists). No Edit / Delete. |
| 3.3.3 | Tap **Copy Text**. | Message text copied to clipboard. |
| 3.3.4 | Tap **Copy Text** on attachment-only message. | Item not shown (or no-op). |
| 3.3.5 | Tap outside menu. | Closes without action. |

## 3.4 Message Editing

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.4.1 | Context menu → **Edit** on your message. | Inline `TextField` replaces content, pre-filled. Helper: "Escape to cancel · Enter to save". |
| 3.4.2 | Modify text, press **Enter** (no Shift). | Edit committed. Content updates. "(edited)" shown. |
| 3.4.3 | Press **Escape**. | Edit cancelled; original restored. |
| 3.4.4 | Clear field, press **Enter**. | Empty rejected. Original remains. |
| 3.4.5 | Click **"save"** helper link. | Same as Enter. |
| 3.4.6 | Click **"cancel"** helper link. | Same as Escape. |
| 3.4.7 | Other user sees edit. | Updated content + "(edited)" via WS. |

## 3.5 Message Deletion

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.5.1 | Context menu → **Delete** on your message. | Confirmation dialog: "Delete this message?" with **Cancel** + **Delete** (red). |
| 3.5.2 | Tap **Cancel**. | Dialog closes. Message not deleted. |
| 3.5.3 | Tap **Delete**. | Message removed for all users (WS `MessageDelete`). |

## 3.6 Emoji Reactions

### Adding a Reaction

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.6.1 | Context menu → **React** or hover **React** button. | Emoji picker dialog (320×340 px, dark bg, 80 emojis, 8 columns). |
| 3.6.2 | Tap an emoji. | Picker closes. **Reaction chip** below message: emoji + count (1). |
| 3.6.3 | Same user taps same emoji again. | Reaction **removed**. Chip count down; disappears at 0. |

### Reaction Chips

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.6.4 | View message with reactions. | `Wrap` row of chips below content. |
| 3.6.5 | "Mine" chip. | Purple border + semi-transparent purple bg. |
| 3.6.6 | "Not mine" chip. | Gray border, darker bg. |

### Toggle via Chip Tap

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.6.7 | Tap **"mine"** chip. | Removed (count down; removed if 0). |
| 3.6.8 | Tap **"not mine"** chip. | Added (count up; styling → "mine"). |

### Real-time Updates

| Step | Action | Expected Result |
|------|--------|----------------|
| 3.6.9 | User B reacts while User A viewing. | Chip **appears in real-time** for User A. |
| 3.6.10 | User B removes reaction while User A viewing. | Chip updates live. |

