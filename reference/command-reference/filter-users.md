# Filter Users

{% hint style="info" %}
Control which senders' messages get forwarded from a source group using **User Whitelist** (only allow specific senders) or **User Blacklist** (block specific senders).

**Requires Platinum plan.** Works for group messages with visible sender info.
{% endhint %}

{% tabs %}
{% tab title="Command" %}
Interactive menu:
`/filter_users`

CLI commands:
- `/filter_users whitelist add <user_id_or_username>` — Allow only messages from this user
- `/filter_users whitelist remove <user_id_or_username>` — Remove a user from the allow list
- `/filter_users blacklist add <user_id_or_username>` — Block messages from this user
- `/filter_users blacklist remove <user_id_or_username>` — Remove a user from the block list
{% endtab %}

{% tab title="Example" %}
For Example

➡️ Only forward messages from user ID **123456789** (then link the rule to your task in `/filter_users`):
`/filter_users whitelist add 123456789`

➡️ Block messages from **@spam_user**:
`/filter_users blacklist add @spam_user`

➡️ Remove **123456789** from the allow list:
`/filter_users whitelist remove 123456789`

To find a user's numeric Telegram ID, forward one of their messages to `@FindMyIDs_Bot` or use `/getuser`.
{% endtab %}
{% endtabs %}
