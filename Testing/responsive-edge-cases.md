> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Responsive Layout & Edge Cases

---

## 10.1 Breakpoint Behaviour

| Step | Setup | Expected Result |
|------|-------|----------------|
| 10.1.1 | Window ≥800 px. | Wide layout: 4-column `Row`. |
| 10.1.2 | Window <800 px. | Narrow `Scaffold` + `Drawer`. Member Panel hidden. |
| 10.1.3 | Resize wide → narrow. | Layout switches. |
| 10.1.4 | Resize narrow → wide. | Layout switches back; Member Panel reappears if server selected. |
| 10.1.5 | Settings ≥500 px. | Sidebar layout. |
| 10.1.6 | Settings <500 px. | Tab layout. |

## 10.2 Narrow Drawer

| Step | Action | Expected Result |
|------|--------|----------------|
| 10.2.1 | Narrow: tap hamburger. | Drawer with Server Rail + Channel Panel. |
| 10.2.2 | Select a server. | Drawer shows that server's channels. |
| 10.2.3 | Select a channel. | Drawer closes; Chat Panel loads channel. |

## 10.3 Network / Connectivity

| Step | Action | Expected Result |
|------|--------|----------------|
| 10.3.1 | Lose network while running. | Existing data visible. New data fails gracefully (no crash). |
| 10.3.2 | Reconnect. | WS reconnects; messages resume. |

## 10.4 Loading States

| Screen | Expected |
|--------|----------|
| App launch (fresh) | Full-screen spinner → Login Screen |
| App launch (cached session) | Full-screen spinner → Home Screen |
| Server with many channels | Spinner in relevant panels |
| Channel with many messages | Spinner in message list |

## 10.5 Empty States

| Screen | Expected |
|--------|----------|
| No channel selected | Icon + "Select a channel" + description |
| Channel with no messages | "No messages yet" |
| Server with no channels | "No channels" |
| Server with no members | "No members" |
| Mention autocomplete no match | Empty list / "No results" |

## 10.6 Error States

| Screen | Expected |
|--------|----------|
| Login failure | Red error banner |
| Message list load failure | Error icon + message + "Retry" |
| Voice connection failure | Red error text |
| Invite creation failure | `SnackBar` error |
| Invite join failure | `SnackBar` error |
| File upload failure | No crash; state reset |
| `fetchServerChannels` / `fetchMembers` failure | Caught; no crash (debug log) |

## 10.7 Reconnection

| Step | Action | Expected Result |
|------|--------|----------------|
| 10.7.1 | Disconnect briefly. | WS drops. |
| 10.7.2 | Reconnect quickly. | WS re-establishes; messages resume. |
| 10.7.3 | Long disconnect → reconnect. | Full `Ready` event re-fetches state. |

## 10.8 Rapid Interactions

| Step | Action | Expected Result |
|------|--------|----------------|
| 10.8.1 | Rapidly send multiple messages. | All sent, correct order. |
| 10.8.2 | Rapidly react / remove / re-react. | Final state correct. |
| 10.8.3 | Rapidly tap channel tiles. | Last tapped channel opens. |
| 10.8.4 | Open Settings during voice call. | Settings opens; voice continues. |

