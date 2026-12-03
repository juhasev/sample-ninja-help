## Project Dashboard

The project dashboard gives a wealth of statistics about your project.

### Toolbar button at the top right corner
- Use the "Reload" -button to update stale data
- Use "View participant list" -button to quickly browser thru the participants

### Statistics at the top
- **Percentage completed** Shows the % of completed Surveys against the Target completes for that project, if you **MOUSE OVER** this % figure, the report is switched to the actual number of completes.
- **Response Rate** is defined as proportion of the total number of completed / invitations * 100%. 
- **Start Rate** (flip side of **Response Rate**) you see **Start Rate** which is calculated started / invitations * 100%.
- **Indicence Rate %** is calculate starts / (starts + completes) * 100.
- **Estimated Incidence Rate** (flip side of **Incidence Rate**) is directly what is entered in the **Project Settings** -> **Basic Settings** -> **Length of Interview**
- **Length of Interview** Reported using 95% percentile average or 2 standard deviations from mean to remove out liers from the data.
- **Estimated LOI** is directly what is entered in the **Project Settings** -> **Basic Settings** -> **Length of Interview**
- **Target Completes** The total target completes for that Project
- **Rating** This is the average survey rating given by the participants
- **Ratings count** is the number of survey ratings given by the participants

> **Response rate, Incidence Rate and Rating** Take color cues from **Panel Settings** -> **Action Thresholds**

### Project status, name and ID

On this line you see:
- Project status - **Online, Closed, Archived** and **Offline**
- Project name
- Project ID

### Project progress chart

This chart plots the Daily and Hourly project progress for the last 72 hours. If you mouse over the chart, the tooltips will tell you exactly how each bar is composed and what the colors mean.

> You can click and highlight a series of days or hour slots, which will be zoomed in for more granular analysis.

If you like, you can export the chart image or its data by clicking on **three dots** at the top right of the chart.

### Outcome statistic to left of the chart

- **Starts** Total number of Started surveys for the project.
- **Completed** Total number of Completed surveys for the project.
- **Quota terminations** Total number of panelists terminated because of Quotas reached for that criteria. Mouse over to see percent from started.
- **Profile terminations** Total number of panelists terminated because of Profile not being suitable for a particular project. Mouse over to see percent from started.
- **Quality terminations** Total number of panelists terminated due to quality. Mouse over to see percent from started.
- **Nonactionable** Total number of panelists returned back as nonactionable. This can happen for example if the panelists are sent to a router that does not find any available surveys.
- **Duplicate terminations** Total number of panelists terminated due to duplicate. Mouse over to see percent from started.
- **Security terminations** Total number of panelists terminated due to security check like **out of country**. Mouse over to see percent from started.
- **Dropouts** Total number of panelist who dropped out from the survey or did not finish the survey. During a live project, "ongoing survey takers" fall in this bucket, so you may see a higher than expected rate at the beginning of the survey.

> **TIP** Mouse over the percentage values to see the actual count.

### Statistics under chart  
- **Number of initiations sent** This shows the total number of email invites.
- **Delivered** shows the % of successfully delivered emails for the project.  If you mouse over it, the system will display “Number of Delivered”.
- **Panel unsubscriptions** shows the % of invited panelists who unsubscribed from the panel using the unsubscribe link in an email of this project. If you mouse over it, the system will display the number of unsubscriptions.
- **Bounced (permanent)** and **Bounced (transient)** show the % of invitations that bounced. If you mouse over them, the system will display the number of bounces. These are color-coded for instant recognition:
  - 2% or less = Green
  - Over 2% = Yellow
  - Over 4% = Dark Orange
  - Over 7% = Red

> If permanent bounces exceed 20% of the invitations sent, once the project has sent more than 1,000 invitations, **Sample Ninja** will automatically stop sending sample to your project. This will generate both a project error and notification sent to the project managers.

- **Complaints** shows the % of invitations reported as spam. If you mouse over it, the system will display the number of complaints. This is color-coded for instant recognition:
  - **No complaints** Green
  - **Any complaint** Yellow
  - **Over 0.5% complaints** Dark Orange
  - **1% or more complaints** Red

> If your project exceeds the 1% complaint rate, once it has sent more than 1,000 invitations, **Sample Ninja** will automatically stop sending samples to your project. Complaints are generated when the recipient flags your email as **SPAM**. This can happen if the recipient doesn't remember signing up or otherwise does not recognize your invitation. This will generate both a project error and notification sent to the project managers.

### Redemption Points allocations for Panellists
- **Total Revenue** Total redemption points allocated thus far for this project in the platform.
- **Rewards Issued** Total redemption points allocated thus far for this project issued to Panellists.
- **Gross Revenue** Is the calculation of **Total Revenue** minus **Rewards Issued**
- **Gross Revenue Margin** Display gross revenue margin.
- **Wasted Reward Points** Displays the total cost of wasted reward points.

> Wasted Reward Points are accumulated when an overinvite is registered. This could indicate that you are attempting to field the project too fast. Each panelist that starts a project when total completes are not met can proceed all the way through, and this can cause target completes to go over.

> Within the **Balancing** segment, keep an eye on the numbers in the quota cells. If these numbers get too high, it means you are trying to complete the project too fast or the quota cells are requiring too many invitations due to a low response rate. This will incur unnecessary costs.
