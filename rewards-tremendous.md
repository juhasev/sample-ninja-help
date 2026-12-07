## Tremendous

Tremendous lets you reward panelists with merchant gift cards, prepaid Visa cards, PayPal payouts, bank transfers, and charity donations across 200+ countries and dozens of currencies.

Unlike the other reward partners, **Sample Ninja sends the Tremendous reward emails from the email address your panelists are already familiar with**. Tremendous hands back a redemption link, and your panel emails it to the panelist, using an email template you control. See **The Reward Email** below. This gives you a fully white-labeled solution.

#### Before You Start

You connect Tremendous from inside Sample Ninja. Sample Ninja takes you to Tremendous, you set up your account there, and Tremendous brings you back. There is nothing to copy or paste between the two.

Have these ready:

- **Your company details.** Tremendous asks for your company name, trading name, company type, registration number, country, address and website so it can verify your business.
- **A way to add money.** Rewards are paid from a balance you hold at Tremendous. You can fund it by bank transfer, wire or credit card.
- **The right person.** Only a user who is allowed to create rewards can connect Tremendous. The **Configure** button is disabled for everyone else.

> One person does the whole setup from start to finish. Agree who that is before you begin.

> A Tremendous account that was opened outside Sample Ninja cannot be connected. The account has to be created through **Connect with Tremendous**. If you already hold a balance in another Tremendous account, it must be transferred to the new account before you can use it for rewards.

#### Connect Your Account

1. Go to **Rewards**, find the **Tremendous** card and click **Configure**.
2. Choose the environment. Pick **Sandbox (testing)** to try things out with test money, or **Live (production)** to send real rewards.
3. Click **Connect with Tremendous**. Sample Ninja takes you to Tremendous.
4. At Tremendous, do three things: fill in your company details, accept the Tremendous terms and conditions, and add a payment method and fund your account.
5. When you are done, Tremendous brings you back to the **Rewards** page in Sample Ninja.
6. Tremendous now checks your company details. You do not need to do anything while you wait.
7. When the check is done, the account connects on its own. Open **Configure** to confirm: it shows a green message saying the account is connected.
8. Click **Manage Rewards** and choose the rewards you want to offer. See **Manage Rewards** below.
9. Click **Enable** on the Tremendous card. Your panelists can now see the Tremendous rewards you chose.

When you come back from Tremendous, a message at the top of the page tells you where you are:

- **Tremendous account connected** — everything is ready. Click **Enable** when you want to start.
- **The Tremendous account setup is not finished yet** — either you left Tremendous before finishing, or Tremendous is still checking your details. Open **Configure** to see which.

If you left Tremendous before you were done, open **Configure** and click **Continue setup** to go back and finish.

#### Checking Where the Setup Stands

Open **Configure** at any time. The message in the dialog tells you what happens next:

- **The Tremendous account setup is not finished** — you still have something to complete at Tremendous. Click **Continue setup**.
- **Tremendous approved the account** — the check is done and the account is about to connect. Close the dialog and open it again in a moment.
- **This account is connected** — you are finished. Rewards are ordered from this account.
- **Tremendous did not approve this account** — contact Tremendous support to find out why. You can click **Start again** to begin a new setup.

Only the person who started the setup can continue it. If somebody else has to take over, they open **Configure** and click **Start again**. This throws away the unfinished setup and starts a new one under their name.

> The sandbox uses the Tremendous "testflight" environment, where nothing costs real money. It is completely separate from your live account.

> Do not use the sandbox for a live panel. Sandbox rewards are not real and your panelists would receive nothing of value.

> **Live (production)** cannot be selected while your panel is in simulation mode.

#### Changing the Environment or the Account

The environment cannot be changed while an account is connected. To move from sandbox to production, or to connect a different Tremendous account, open **Configure** and click **Connect again**.

Connecting again drops the current connection:

- Tremendous rewards are disabled until the new connection is complete. Click **Enable** again afterwards.
- Do not retry held redemptions until the new connection is complete.
- Rewards that are still pending at Tremendous cannot be completed from Sample Ninja if you connect a different Tremendous account. The confirmation dialog tells you how many there are. Wait for them to complete first if you can.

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

- **"Failed to retrieve balance"** on the Tremendous card — Sample Ninja could not read the balance from Tremendous. Reload the Rewards page first, because Tremendous may have been unavailable for a moment. If the message stays, open **Configure** and check that the account is still connected. If it is, contact support.
- **Catalog is empty** — use the refresh button in the catalog dialog. If it stays empty, open **Configure** and check that the account is connected.
- **"Tremendous Connect is not available for this environment"** in the Configure dialog — the environment you selected is not set up for your panel yet. Contact support.
- **"... started the Tremendous setup. Only that administrator can continue it."** — another administrator began the setup. Ask them to finish it, or click **Start again** to discard their setup and run it yourself.
- **Redemptions stuck in soft-failed state** — usually an empty balance or a temporary Tremendous outage. The notification you received names the cause and the fix. Retry from the Redemptions screen once resolved.
- **Panelist did not receive the reward email** — check the address on their profile and ask them to look in their spam folder, then resend. The reward email is sent by your panel, so it follows the same delivery and bounce handling as your other panel emails.
- **"This reward was delivered by Tremendous itself and has no redemption link"** when resending — that reward was issued before Sample Ninja took over the reward email, so there is no link to regenerate. Issue the panelist a new reward instead.
- **Order shows PENDING** — the order is awaiting settlement or a manual approval rule configured in your Tremendous dashboard. The system checks pending orders every few minutes and completes them automatically. For fully automatic processing, disable order approvals in the Tremendous dashboard (**Team settings → Approvals**).

#### Disable

Disables Tremendous completely. Your panelists can no longer see or request Tremendous rewards, and approved Tremendous redemptions will not be processed until you re-enable the integration. Your configuration and reward selection are kept.
