## Bot detection

The **Bot detection** tab shows how many registrations and project entries looked like they were made by software instead of a person. It covers the sub panel of this member app for the last 30 days.

> This tab is only shown to Sample Ninja staff.

> Everything here is recorded for observation only. Nobody is blocked, no security event is created and no quality score changes because of these signals.

#### How it works

Every time somebody submits a registration survey or opens a project link, the page checks how it was used and what kind of browser used it. Each thing that looks automated is called a **signal**. A registration or project entry with at least one signal is called **flagged**.

A signal is a hint, not a verdict. Some signals are almost never raised by a person, others are raised by ordinary people every day. The help button of the **Signals raised** list explains each one.

#### Statistics at the top

- **Registrations checked** The number of registration surveys that were submitted and checked. It includes registrations that failed or were given up after the submit.
- **Flagged registrations** The registrations that raised at least one signal. The percentage in brackets is their share of the registrations checked.
- **Registrations caught by a trap** The registrations that filled in something only software can see. This is the number to watch, a person practically never ends up here.
- **Flagged project entries** The project entries that raised at least one signal.

> Project entries are only stored when they raise a signal, so there is no total to compare them with and no percentage.

#### Daily chart

One column per day, in your own time zone.

- **Clean registrations** (green) Registrations with no signal.
- **Flagged registrations** (red) Registrations with at least one signal.
- **Flagged project entries** (yellow line) Project entries with at least one signal.

A sudden tall red part on one or two days usually means a wave of automated sign-ups. A thin red part on every day is normal, see the weak signals in the **Signals raised** help.

> **MOUSE OVER** a column to see the numbers of that day. Click a name in the legend to hide or show it.

#### Good to know

- A project that is shared by several sub panels counts its flagged entries on each of them.
- When a registration survey is submitted more than once in the same session, only the last attempt is kept.
- The limits behind some signals are first estimates. They will be adjusted once enough real data has been collected.
- Use the **Reload** button at the top right to refresh the numbers.
