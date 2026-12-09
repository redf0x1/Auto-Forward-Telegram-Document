# Connect X (Twitter) with OAuth 2.0

Starting **December 1, 2026**, X disabled OAuth 1.0a for all newly created X Apps. Auto Forward supports **X OAuth 2.0 (PKCE)** so you can connect new X Apps securely in a few taps, while continuing to support older X Apps that use OAuth 1.0a.

## Prerequisites

- An X Developer account at [developer.x.com](https://developer.x.com/) with an active Project and App.
- Auto Forward Publish Center access in the Telegram bot.

## Step 1: Configure your X App in X Developer Console

1. Open [X Developer Console](https://developer.x.com/) and select your App.
2. Go to **User authentication settings** (or **Authentication settings**).
3. Configure the following fields:
   - **App permissions:** Select **Read and write** (required for posting and media uploads).
   - **Type of App:** Select **Web App, Automated App or Bot** (confidential client) or **Native App** (public PKCE client).
   - **Callback URI / Redirect URL:** Paste this exact URL:
     ```text
     https://api-v2.autoforwardtelegram.com/oauth/x/callback
     ```
   - **Website URL:** Enter your website or profile URL (for example, `https://autoforwardtelegram.com`).
4. Save your settings.
5. Copy your **OAuth 2.0 Client ID** (and **Client Secret** if X provides one for your app type).

## Step 2: Connect X in the Auto Forward Telegram Bot

1. Open the Auto Forward Telegram bot and go to **Publish Center** -> **Connections** -> **Add Connection** -> **X (Twitter)**.
2. Choose **OAuth 2.0 (Recommended)**.
3. Enter a **Label** to identify this X account (for example, `My News X`).
4. Paste your **Client ID** when prompted.
5. Paste your **Client Secret**, or tap **Skip** if your X App is a Public / Native App that does not have a Client Secret.
   - The bot deletes secret messages from chat automatically after reading them.
6. Tap the **Authorize on X** button to open X in your browser.
   - The authorization link is single-use and valid for **15 minutes**.
7. Review the requested permissions (`tweet.read`, `tweet.write`, `users.read`, `media.write`, `offline.access`) and tap **Authorize app**.
8. Once your browser shows **X account connected**, return to Telegram and tap **Check Connection** (or refresh your connections list). Your X account will appear as **Connected** with your `@username`.

## Step 3: Reconnecting an X Account

Auto Forward automatically refreshes your X OAuth 2.0 session in the background. If you revoke the app on X or your connection ever shows **Reconnect required**:

1. Open **Publish Center** -> **Connections** -> select your X account.
2. Tap **Reconnect** and choose **OAuth 2.0**.
3. Follow the authorization link and sign in with the **same X account**.
   - Reconnecting in place preserves all existing forwarding/publishing tasks attached to that connection.
   - Authorizing a different X account on an existing connection is blocked for safety (`Different X account`).

## Legacy X Apps (Created Before December 1, 2026)

Existing OAuth 1.0a connections continue working without any action required. If you still have an older X App with OAuth 1.0a keys enabled, you can choose **OAuth 1.0a (Legacy App)** when adding or reconnecting an X account.
