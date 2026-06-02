> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Composer — Message Input, Typing Indicators, Mention Autocomplete

---

## 5.1 Message Input

| Step | Action | Expected Result |
|------|--------|----------------|
| 5.1.1 | Click into input field. | Focus, blinking cursor. |
| 5.1.2 | Type single line. | 1 line height. |
| 5.1.3 | Type multi-line (Shift+Enter or wrap). | Grows to 6 lines then scrolls. |
| 5.1.4 | Hint text. | "Message {channel name}". |
| 5.1.5 | Empty field, press Enter. | Nothing sent. |
| 5.1.6 | Type text, press Enter / tap **Send** (primary `IconButton`). | Message sent. Field cleared. Message appears in list. |

## 5.2 Typing Indicators

| Step | Action | Expected Result |
|------|--------|----------------|
| 5.2.1 | User A, User B in same channel. User A has channel open. | No indicator. |
| 5.2.2 | User B starts typing. | ~2.5 s later User A sees: "*{UserB} is typing…*" (italic, above input). |
| 5.2.3 | User B stops for 2.5+ s. | Indicator disappears for User A. |
| 5.2.4 | User B sends message. | Indicator immediately disappears. |
| 5.2.5 | User B + User C both typing. | "*{UserB} and {UserC} are typing…*". |
| 5.2.6 | 3+ users typing. | "*Several people are typing…*". |
| 5.2.7 | Typing user never sees their own indicator. | Correct. |

## 5.3 Mention Autocomplete

| Step | Action | Expected Result |
|------|--------|----------------|
| 5.3.1 | Type `@` in input. | Popup appears above input with `ListView` of matching members (all server members, or cached users in DM view). |
| 5.3.2 | Type partial name (e.g. `@al`). | List filters in real-time: username/nickname contains "al" (case-insensitive). |
| 5.3.3 | Type `@zzzzz` (no match). | Empty popup / "No results". |
| 5.3.4 | Press **ArrowDown**. | Selection highlight moves down. |
| 5.3.5 | Press **ArrowUp**. | Selection moves up. |
| 5.3.6 | Press **Enter** while highlighted. | `@query` replaced with `<@userId>`. Popup closes. |
| 5.3.7 | Tap username in list. | Same as Enter. |
| 5.3.8 | Press **Escape**. | Popup closes without inserting. |
| 5.3.9 | Send message with mention. | Tagged user receives mention badge (see [unread.md](unread.md)). |

