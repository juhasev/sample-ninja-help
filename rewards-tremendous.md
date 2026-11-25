## Tremendous

Tremendous lets you reward panelists with merchant gift cards, prepaid Visa cards, PayPal payouts, bank transfers, and charity donations across 200+ countries and dozens of currencies.

Unlike the other reward partners, **Sample Ninja sends the Tremendous reward emails from the email address your panelists are already familiar with**. Tremendous hands back a redemption link, and your panel emails it to the panelist, using an email template you control. See **The Reward Email** below. This gives you a fully white-labeled solution.

#### Before You Start

You will need:

Sandbox account to try things out. You can create one out by visiting https://app.testflight.tremendous.com 

OR

A Tremendous account with a funded balance (**Tremendous dashboard → Billing**). Rewards are paid from this pre-funded balance.

**Final step:** Create an API key, created in the Tremendous dashboard under **Team settings → Developers → API keys**.

> Keep your API key secret. Anyone holding the key can send rewards from your balance. The key is stored encrypted and is never displayed again after saving — if you lose it, create a new one in the Tremendous dashboard and update the configuration.

#### Configure

1. Click the **Configure** button on the Tremendous card.
2. Select the environment: **Sandbox (testing)** or **Live (production)**.
3. Paste your API key and click **Save**.
4. Click **Enable** to make Tremendous rewards available to your panelists.

Saving the configuration automatically downloads the Tremendous product catalog in the background. This normally takes under a minute.

To change the environment or replace the API key later, open Configure again and flip the **Replace credentials** switch. Leaving the switch off keeps your stored key unchanged.

> Sandbox mode connects to the Tremendous "testflight" environment where orders never draw real funds. The TestFlight environment is completely separate from your live account.

> Do not use the sandbox mode in production. Sandbox rewards are not real and panelists would receive nothing of value.

#### Manage Rewards

Click **Manage Rewards** to open the catalog:

- The **Catalog** tab lists every product available to your Tremendous account. Use the search field and the country selector to narrow the list. Click **Select** on a product to choose the denominations (card values) you want to offer, or add a custom value within the product's allowed range.
- The **Rewards** tab shows what your panelists currently see. From here, you can review, inspect (description and legal disclosure), and delete individual reward values.

Each product defines which countries, currencies, and value ranges it supports. Panelists are only shown rewards matching their local currency.

#### Catalog Updates

Tremendous can change its catalog at any time, for example by changing the values of a product or by retiring it. Sample Ninja downloads the catalog again once a day and checks every reward you offer against it. You can also run the same update at any time with the refresh button in the catalog dialog.

When a value you offer is **no longer available**, the product is no longer offered in the currency of the reward, or Tremendous retires the product:

- The reward is hidden from your panelists, so nobody can redeem it.
- The reward stays in your list with the **EXPIRED** label. Hover over the label to see why and what Tremendous offers now.
- Users with the **Rewards Manager** role receive a notification in the app and by email.

To keep offering the product, delete the expired value and add one that Tremendous still offers. If Tremendous makes the value available again, the reward becomes visible to panelists automatically, unless you had hidden it yourself.

When the values of a product **change but the values you offer are still valid**, your rewards stay as they are. Users with the **Rewards Manager** role receive a notification that lists the new values, so you can decide whether to add new ones.

#### How Redemptions Work

1. A panelist redeems a Tremendous reward in the member app. Points are deducted immediately.
2. The redemption waits for approval in **Redemption Approvals** (like any other partner).
3. Once approved, the system places the order with Tremendous within a few minutes.
4. Sample Ninja emails the redemption link to the panelist's registered email address. Opening the link takes the panelist to Tremendous, where they pick how to receive the value if the product allows choices.

Because the email comes from your panel, it uses your own sender address, logo and colors — the same as every other email your panel sends.

#### The Reward Email

Tremendous does not email your panelists. Your panel delivers every Tremendous reward using a dedicated template called **Reward redemption link**.

You will find it under **Sub Panels → (your sub panel) → Email Templates → Transactional**, and you can edit it exactly like any other email template — copy, colors, logo, sender name, and signature. Perfectly matching your style.

> Each sub panel keeps its own copy of the template, and each locale its own translation. Edit the locales your panelists actually use.

These substitution variables are available in the subject, body, preheader, signature and bottom block:

- `[reward-name]` — the name of the reward, for example *Amazon.com Gift Card*
- `[reward-value]` — the value and currency of the reward, for example *10.00 USD*

The action button carries the redemption link.

> **Do not remove the action button.** It is the only way the panelist can claim the reward.

#### Balance

The figure shown on the Tremendous card is the available amount of your pre-funded Tremendous balance. Pending top-ups are not included until Tremendous clears them.

If the balance runs out, affected redemptions are **soft-failed**: the panelist keeps their redemption, administrators are notified, and the redemption can be retried from the Redemptions screen after you top up your account. After three failed attempts, the redemption is refunded to the panelist automatically.

#### Resending a Reward

If a panelist reports a missing reward email, open **Redemptions**, locate the redemption in the history, and click **Resend**. Your panel generates a brand-new redemption link and sends the reward email again.

To send it somewhere else, type an address into the **Enter alternate email** field before resending. This is useful when the panelist mistypes their address or has lost access to their mailbox.

> Only ever resend to an address the panelist controls. Whoever receives the email can claim the reward. Authenticate your panelist with some other piece of information before sending. Do not get scammed.

#### Troubleshooting

- **"Failed to retrieve balance"** on the Tremendous card — the API key is invalid, was revoked, or belongs to the wrong environment (sandbox key with Live mode selected, or vice versa). Re-check the configuration.
- **Catalog is empty** — the initial download may still be running; use the refresh button in the catalog dialog. If it stays empty, verify the API key.
- **Redemptions stuck in soft-failed state** — usually an empty balance or a temporary Tremendous outage. The notification you received names the cause and the fix. Retry from the Redemptions screen once resolved.
- **Panelist did not receive the reward email** — check the address on their profile and ask them to look in their spam folder, then resend. The reward email is sent by your panel, so it follows the same delivery and bounce handling as your other panel emails.
- **"This reward was delivered by Tremendous itself and has no redemption link"** when resending — that reward was issued before Sample Ninja took over the reward email, so there is no link to regenerate. Issue the panelist a new reward instead.
- **Order shows PENDING** — the order is awaiting settlement or a manual approval rule configured in your Tremendous dashboard. The system checks pending orders every few minutes and completes them automatically. For fully automatic processing, disable order approvals in the Tremendous dashboard (**Team settings → Approvals**).

#### Disable

Disables Tremendous completely. Your panelists can no longer see or request Tremendous rewards, and approved Tremendous redemptions will not be processed until you re-enable the integration. Your configuration and reward selection are kept.
