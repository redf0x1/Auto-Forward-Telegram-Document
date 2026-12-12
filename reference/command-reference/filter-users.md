# Filter Users

{% hint style="info" %}
Control which senders' messages get forwarded from a source group using **User Whitelist** (only allow specific senders) or **User Blacklist** (block specific senders).

**Requires Platinum plan.** Works for group messages with visible sender info.
{% endhint %}

{% tabs %}
{% tab title="Command" %}
Interactive menu:
`/filter_users`

CLI commands (after adding a rule via CLI, assign it to your task in `/filter_users` or `/forward` → task → **User Whitelist/Blacklist** so it applies to that task):
- `/filter_users whitelist add <user_id_or_username>` — Save a user to your allow list
- `/filter_users whitelist remove <user_id_or_username>` — Remove a user from your allow list
- `/filter_users blacklist add <user_id_or_username>` — Save a user to your block list
- `/filter_users blacklist remove <user_id_or_username>` — Remove a user from your block list
{% endtab %}

{% tab title="Example" %}
For Example

➡️ Only forward messages from user ID **123456789** (then link the rule to your task in `/filter_users` or `/forward`):
`/filter_users whitelist add 123456789`

➡️ Block messages from **@spam_user** (then link the rule to your task in `/filter_users` or `/forward`):
`/filter_users blacklist add @spam_user`

➡️ Remove **123456789** from the allow list:
`/filter_users whitelist remove 123456789`

To find a user's numeric Telegram ID, forward one of their messages to `@FindMyIDs_Bot` or use `/getuser`. Prefer the numeric Telegram ID over `@username` when available, because numeric IDs remain valid even if the user later changes their username.

If `@FindMyIDs_Bot` replies **"The ID is hidden"** (because the sender enabled Telegram's Forwarded Messages privacy setting):
1. Check their profile in the source group for a public `@username` — you can add `@username` directly in `/filter_users` or User Whitelist/Blacklist (or send `@username` to `@FindMyIDs_Bot` to look up their numeric ID).
2. If they have no `@username`, temporarily add them to your Telegram contacts (or open a chat with them), send `/start` to `@FindMyIDs_Bot`, tap **User**, and select them to retrieve their numeric ID. You can remove them from contacts afterward.
{% endtab %}
{% endtabs %}
