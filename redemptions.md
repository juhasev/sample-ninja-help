## Redemptions

The pending redemption requests must be manually approved before the panelist gets their rewards. You may use the blue arrow down button to approve redemptions for a single panelist. Select the redemptions using the checkbox on the left and then click the **APPROVE** or **REJECT** button at the bottom of the page. If you want to view the processed redemptions, select the **HISTORY** -tab.

### Abbreviated columns
- Days = Days as a member of your panel
- Completes = Number of completed surveys lifetime

> You should review the panelist account before approving redemptions.

### Filtering options
You can use the search field to find any panelist by first name, last name, panelist ID or email. If you would like to view redemption requests for any given Subpanel (s), you may do so by clicking the filter icon.

> Use the **REMEMBER FILTER** button to set this as your default filter, e.g., if you only approve redemptions for, say, the Italian Sub Panel.

> This works in either in the **APPROVALS** -tab or the **HISTORY** -tab.

### Approvals tab

This table displays redemption requests from panelists to redeem their points for rewards. Select one or more redemption requests and either choose to **APPROVE SELECTED** or **REJECT SELECTED**. Sample Ninja will execute the redemption with the vendor in the next fifteen minutes when a reward request is approved.

#### Quality Score
You should pay attention to the panelist’s **Quality Score**, which indicates bad behavior. The quality score ranges from 0 (bad) to 100 (good). Click the edit panelist button to view the “Quality” tab. Consider unsubscribing or blacklisting panelists with suspicious or low-quality behavior. 

> If you reject redemption requests, the panelists are fully refunded.

### Custom Rewards Tab
If you use **Custom Rewards**, your approvals are done in this tab. You may download a list of custom rewards and then mark rewards processed manually.

### History tab

View historical approvals data and monitor partner statuses. 

> If you mouse over the **info** icon, you will see a popup that contains any reward partner-supplied data. This data varies by vendor but can be useful for troubleshooting purposes. Click on the icon to copy all the data.

#### Soft-failed redemptions

A redemption shows **SOFT FAILED** when the reward partner could not place the order for a reason that has nothing to do with the panelist, for example an empty balance or an outage. The points are not refunded and the redemption waits for you. Hover over the label to see the category and the reason. Two actions are available for Tango Card, Tremendous and Virtual Incentives:

- **Retry** sends the redemption to the partner again. If the partner already holds an order for it from an earlier attempt, Sample Ninja records that order and does not place a second one. This also works when the reward has since expired or been removed, or the panelist has unsubscribed.
- **Fail and refund** fails the redemption and returns the points to the panelist. Sample Ninja first asks the partner whether it holds an order for the redemption. If the partner holds an order that can still be delivered, or the partner cannot be reached, the refund is refused and the message tells you why.

> If a refund is refused because the partner holds an order, use **Retry** to record the reward as delivered, or cancel the order with the partner first. This keeps you from paying for a reward and refunding its points.

#### Tango Card statuses

**COMPLETE** Transaction was completed

**FAILED** Transaction failed. The redemption cost was refunded to the panelist.

#### PayPal Statuses

**SUCCESS** Funds have been credited to the recipient’s account.

**FAILED** This payout request has failed. The redemption cost was refunded to the panelist.

**PENDING** Your payout request was received and will be processed.

**UNCLAIMED** The recipient of this payout does not have a PayPal account. A link to sign up for a PayPal account was sent to the recipient. However, the funds will be returned to your account if the recipient does not claim this payout within 30 days.

**RETURNED** The recipient has not claimed this payout, so the funds have been returned to your account.

**ON HOLD** This payout request is being reviewed and is on hold.

**BLOCKED** This payout request has been blocked.

**REFUNDED** This payout request was refunded.

**REVERSED** This payout request was reversed.

The following additional errors may also occur while communicating with PayPal

**AUTHORIZATION_ERROR** This error means that your account is not eligible for using PayOuts API. You must have Business Account with PayPal and have requests specifically to allow your account to be used for the **PayOuts** API.

**UNKNOWN** This error can be returned in rare cases. The most likely cause is that your account keys are incorrect or there is some other issue authenticating with PayPal. Other possible causes include account setup problems like not enabling PayOuts API or Transaction Search, which are required. Please reach out to support @ sampleninja.io if you have any questions.

More details about the errors can be found below:
https://developer.paypal.com/docs/api/payments.payouts-batch/v1/#errors

### Export redemptions
Click on the download button (cloud icon with downwards arrow in the top right corner) and select the date range and desired filters to export redemption information to a CSV file. The default configuration includes all approved redemptions processed for the calendar year.

> Note that the filter works on logic that supports satisfying the filter criteria, i.e., if **FAILED**, **APPROVED**, and **PROCESSED** are all selected, the system will only export redemptions that were processed and approved but failed. To show all failed or rejected redemptions, solely tick **FAILED**. To show all approved/completed redemptions, solely tick **APPROVED**. To show redemptions irrespective of status, exclusively tick **PROCESSED**.

> While the redemptions on the UI are always displayed by the requested date, the export transactions (summary or by line) are always exported based on the transaction date or when the money changed hands date.

> Toggle on **Export all dates**, to download all redemptions that satisfy the chosen filter criteria, i.e., this will include every redemption from the first to the most recent based on the filter criteria. Example: All processed redemptions will be exported with **Export all dates** toggled on and **PROCESSED** ticked.





