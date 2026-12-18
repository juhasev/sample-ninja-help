## Fraud
The level of fraud is determinated by issuing security events for various reasons. The fraud score is recorded to system variable FRAUD_SCORE and can be used in filtering and queries. Essentially the fraud score increments for any security events and descrements for good behavior.

### Event types

#### IS PROXY
Panelist is using public VPN service or other service that masks users true location.

#### IS HOSTED
Panelist IP address is originating from a hosted server. Servers are typically used
as proxies to hide users true location.

#### IS BOT
Panelist is detected as bot.

#### DUPLICATE FINGERPRINT
Duplicate project fingerprint.

#### FINGERPRINT MISMATCH
Project fingerprints do not match from start to end.

#### IS OUT OF COUNTRY
Panelist is out of country.

#### LOCATION
Impossible location change for example LA to New York in 2 hours.

#### LINK MANIPULATION
Panelist has potentially engaged in link manipulation, meaning they returned from a survey with a link they changed or built themselves instead of the one the survey gave them. The event is triggered in two cases:

- **The project uses exit link hashing** and the panelist returns with a link whose hash is missing or wrong.
- **The project does not use exit link hashing** and the panelist returns as completed in under 5% of the estimated project LOI. The limit is never shorter than 30 seconds: with a 15 minute LOI it is 45 seconds, with a 5 minute LOI it is 30 seconds.

In both cases the session is recorded with the status **Security**. The panelist earns no reward, and the session is not counted as a complete in the project or its quotas.

The timing check is not run for projects with an LOI of one minute, for test links, for outcomes that the survey platform reports through the API, or while you are logged in to the admin site in the same browser.

> The timing check only catches a panelist who returns too fast. A panelist who waits before calling the complete link is not caught by it. If your survey platform can sign its redirect back to the panel, turn on exit link hashing under **Edit Project -> Survey Links -> Exit links**. That is the only reliable protection against fake completes.

> Set the project LOI as accurately as you can. If the LOI is set much longer than the survey really takes, a genuine panelist who finishes quickly can be flagged and lose the reward.

#### REFER FRIEND
Refer a friend error or potential abuse. Multiple checks are run for example if we detect that panelist referred themself with a new email or is otherwise attempting to create multiple accounts.

#### SURVEY SECURITY
Returned back from a survey with security status.

#### DUPLICATE
Survey exit duplicate or reconciled as duplicate.

#### COOKIED DELETED
Panelist deleted tracking cookie intentionally or using a incognito window. It is very unsual to delete cookies repetably unless you are trying game the system using ingognito window, virtual machine, residentiual proxy etc... Repeated warning here should not be taken lightly. You may ask yourself when did you delete you cookies last time?

#### STOLEN COOKIE
Panelist device contained cookie that belongs to an another panelist. If you see this security event, it is likely that the panelist has registered multiple accounts to game the system.

#### SPOOFED LOCATION
Panelist is attempting to hide their true location. Sample Ninja runs WebRTC check which in many cases reports back user's true location. WebRTC is enabled by default in all browsers and basically enables you to participate in video conferences. If WebRTC is disabled is very likely the panelist is intentionally trying to hide their through location.

#### LIKELY PROXY
If panelist WebRTC check does not pass then Sample Ninja measures cross ping latency to determine if potential proxy sits in between the user and the requesting IP address. Its worth noting that vast majority of Internet connected devices are always behing NAT and thus cross ping cannot be run. If you see this event then it is very likely panelist is trying to hide their real location using proxy services.

#### COMPLETED, PROFILE and QUOTA
Each time panelist completes project with status "completed","quota" or "profile" the FRAUD score is decreased or healed to reward for good behaviour.

### Which checks are running

Most of the checks above are switched per sub-panel under **Sub panels** -> **Security**, so the
same panelist can be terminated on one sub-panel and let through on another. If you are expecting
an event type and never see it, check that switch first.

One is worth calling out because operators are often surprised by it:

- **DUPLICATE FINGERPRINT** is only checked when **Fingerprint mismatch** is on. With that switch
  off, no event is recorded and no points are taken away.

### Points shown against an event

Each event shows the points that were actually taken away when it was recorded, not the current
configured value for that event type. An event recorded while its check was switched off shows no
deduction.

> Events recorded before this was introduced have no stored value, so they still show the current
> configured points for their event type. If you are reconciling a long history, treat the older
> entries as indicative rather than exact.

A panelist who returns to the same project while still failing the same check is flagged and
redirected again, but is only charged once for that event on that project.
