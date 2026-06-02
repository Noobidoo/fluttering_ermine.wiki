> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Unread Tracking — Channel Dots, Mention Badges, Mark as Read, Server Dots

---

## 6.1 Unread Indicators on Channels

| Step | Action | Expected Result |
|------|--------|----------------|
| 6.1.1 | Log in after User B sent messages while offline. | Channels with unread messages: **green dot** (8×8) on icon top-right, **bold** white name. |
| 6.1.2 | User B sends new message in channel User A is viewing. | Real-time update: bold name + green dot appear. |
| 6.1.3 | User A selects the unread channel. | Dot disappears. Name returns to normal weight. |
| 6.1.4 | Mark channel as read programmatically. | Unread state cleared. |

## 6.2 Mention Badge

| Step | Action | Expected Result |
|------|--------|----------------|
| 6.2.1 | User B sends `@UserA` in a channel. | **Red pill badge** on channel tile showing mention count (1). |
| 6.2.2 | Two more `@UserA` in same channel. | Badge → **3**. |
| 6.2.3 | User B mentions User A in different channel. | That channel also gets a badge. |
| 6.2.4 | User A opens channel with badge. | Badge **disappears** for that channel. |
| 6.2.5 | Channel with no mentions. | No red badge (even if unread). |

## 6.3 Mark Channel as Read

| Step | Action | Expected Result |
|------|--------|----------------|
| 6.3.1 | Have unread channel. | Green dot + bold name. |
| 6.3.2 | Select (open) the channel. | `PUT /channels/{id}/ack/{messageId}` called. Dot cleared. Mentions cleared. |
| 6.3.3 | Switch away and back (no new messages). | Stays read. |
| 6.3.4 | User B sends new message. | Becomes unread again. |

## 6.4 Server Unread Dot

| Step | Action | Expected Result |
|------|--------|----------------|
| 6.4.1 | User B sends messages to channels in Server X. | Server X rail icon: **green dot** (12×12, top-right). One dot per server. |
| 6.4.2 | Read **all** unread channels in Server X. | Server dot disappears. |
| 6.4.3 | User B sends to 3 channels in Server X. | Still one dot. |
| 6.4.4 | User B sends only to Server Y, not X. | Server X: no dot. Server Y: dot. |

