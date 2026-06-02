> **DRAFT** — This test plan was stubbed by an AI and needs human verification before use.
> Results may be inaccurate or incomplete.

# Login & Authentication

---

## 1.1 Initial Load

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.1.1 | Launch app with no saved session. | Full-screen `CircularProgressIndicator` while `AuthState` initialises. |
| 1.1.2 | Loading completes. | **Login screen** shown: chat bubble icon, "Fluttering Ermine" title, "Revolt Chat" subtitle, "Sign in with your Stoat account credentials." |

## 1.2 Login Form — Basic Fields

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.2.1 | View the form. | Two fields: **Email/Username** (email keyboard) and **Password** (obscured, eye icon suffix). |
| 1.2.2 | Tap eye icon in password field. | Password text toggles between plain and obscured. |
| 1.2.3 | Leave both fields empty, tap **Sign In**. | Button disabled. No API call. |
| 1.2.4 | Enter valid credentials, tap **Sign In**. | Button shows inline spinner. On success: navigates to **Home Screen**. |

## 1.3 Login Form — Custom Server

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.3.1 | Tap **"Custom server"** label. | **API Base URL** field expands (URL keyboard). |
| 1.3.2 | Tap again. | Field collapses. |
| 1.3.3 | Enter invalid URL + credentials, tap **Sign In**. | Error banner shown. |
| 1.3.4 | Enter valid custom URL + credentials, tap **Sign In**. | Login proceeds against custom server. |

## 1.4 Login — Error State

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.4.1 | Wrong credentials, tap **Sign In**. | **Red error banner** below subtitle with error message. |
| 1.4.2 | Edit any field. | Error banner **disappears**. |
| 1.4.3 | Submit correct credentials. | Login succeeds. |

## 1.5 Session Persistence

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.5.1 | Log in successfully. | Token stored. |
| 1.5.2 | Close and relaunch app. | Skips login → loading spinner → **Home Screen**. |
| 1.5.3 | Log out (see [`navigation.md`](navigation.md#33-logout)). | Token cleared. Next launch shows **Login Screen**. |

## 1.6 Keyboard Submission

| Step | Action | Expected Result |
|------|--------|----------------|
| 1.6.1 | Fill email, tap **Next** on keyboard. | Focus moves to password. |
| 1.6.2 | Fill password, tap **Go**/ **Submit**. | Login submitted. |

