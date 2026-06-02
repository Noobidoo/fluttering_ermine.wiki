> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Reply & Attachments — Reply Flow, File Upload, Image Viewer

---

## 4.1 Reply to Message

| Step | Action | Expected Result |
|------|--------|----------------|
| 4.1.1 | Context menu → **Reply** on any message. | **Reply bar** above input: reply icon, author name (purple), truncated content (60 chars) or "(attachment)", purple left border (3 px), close (X) icon. |
| 4.1.2 | Type message and send. | Message sent with `replies` field referencing original. **Reply preview** in bubble above content: purple left border, reply icon, author name, truncated content. |
| 4.1.3 | Reply to attachment-only message. | Preview shows "(attachment)". |
| 4.1.4 | Tap **X** on reply bar (not sending). | Reply bar dismissed. Input returns to normal. |
| 4.1.5 | User A replies to User B's message (cross-user). | User B sees reply quote with correct original reference. |

## 4.2 File / Image Attachment Upload

| Step | Action | Expected Result |
|------|--------|----------------|
| 4.2.1 | Tap **attach** icon (paperclip, left of input). | File picker opens. |
| 4.2.2 | Select an image. | Spinner appears next to attach icon during upload. |
| 4.2.3 | Upload completes. | **File chip** above input with filename + delete (X). |
| 4.2.4 | Select multiple files. | Multiple chips in `Wrap`. |
| 4.2.5 | Tap **X** on a chip before sending. | That attachment removed. |
| 4.2.6 | Add text + attachment, send. | Sent with attachment displayed inline. |

## 4.3 Image Attachment Rendering

| Step | Action | Expected Result |
|------|--------|----------------|
| 4.3.1 | View message with image (.png/.jpg/.jpeg/.gif/.webp). | Thumbnail (max 400×300) inline in bubble. |
| 4.3.2 | Tap thumbnail. | Opens [Image Viewer](#44-image-viewer). |

## 4.4 Image Viewer

| Step | Action | Expected Result |
|------|--------|----------------|
| 4.4.1 | Tap image thumbnail. | Full-screen dialog, transparent bg, `InteractiveViewer`, close button (X) top-right. |
| 4.4.2 | Pinch to zoom. | Zoom 0.5×–4.0×. |
| 4.4.3 | Pan while zoomed. | Image pans within viewport. |
| 4.4.4 | Tap close button. | Returns to chat. |

## 4.5 Non-Image Attachment

| Step | Action | Expected Result |
|------|--------|----------------|
| 4.5.1 | View message with .pdf (or other non-image). | File card: file icon + filename (purple). |
| 4.5.2 | Tap file link. | Opens in external app via `url_launcher`. |

