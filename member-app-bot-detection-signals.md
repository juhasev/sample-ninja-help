## Signals raised

This list shows every signal, how many registrations and project entries raised it in the last 30 days, and the share of all checked registrations.

> One registration can raise several signals, so the rows add up to more than the number of flagged registrations.

#### How to read the colors

- **Red** signals are strong. A person using an ordinary browser should never raise them.
- **Grey** signals are weak. Ordinary people raise them too, most often because their browser or password manager fills in the form for them.

A single grey signal on its own usually means nothing. A red signal, or several grey signals on the same registration, is worth a closer look.

> Click the **REGISTRATIONS** or **PROJECT ENTRIES** heading to sort the list.

### Strong signals

#### Hidden field filled

The registration survey contains a field that people cannot see, cannot reach with the keyboard and do not hear with a screen reader. A person leaves it empty because for them it does not exist. Software that reads the page and fills every field it finds fills this one too.

Registrations only.

#### Hidden instruction followed

Next to the hidden field there is a short note that people cannot see. It asks automated assistants to type a certain word into the hidden field. Only something that reads the text of the page and does what it says will type that word. This is how AI agents behave, so this is the clearest sign of an AI agent filling in the survey.

It always comes together with **Hidden field filled**. Registrations only.

#### Browser reports automation

Browsers that are driven by automation tools carry a standard marker saying that software is in control, and the page can read it. The tools used to build bots and test scripts switch it on by default.

> A missing marker proves nothing. A careful bot author can hide it, so a browser without it can still be automated.

Registrations and project entries.

#### Headless browser

The browser introduces itself as a headless browser. That is a browser running without a window, typically on a server where nobody is looking at a screen.

Registrations and project entries.

### Weak signals

#### Text without typing

A text answer, like a name, email address or phone number, appeared in a question without a single key press and without a paste.

Who else does this: the autofill of the browser, password managers and voice dictation. Expect this to be the most common signal.

Registrations only.

#### Scripted typing or clicks

The browser marks every key press and click as coming either from the real keyboard and mouse or from a script running in the page. This signal means at least one of them came from a script.

Who else does this: password managers and form filling extensions, which type into fields with a script.

Registrations only.

#### Clicks without mouse travel

A person moves the mouse across the page between two clicks, which the browser reports as dozens of small movements. Software that clicks at exact positions jumps straight there, with hardly any movement at all. The signal is raised when there were several mouse clicks but almost no movement between them.

It is not checked on phones and tablets, where there is no pointer to move.

Registrations only.

#### Answered instantly

Half of the questions or more were answered in well under a second each. Reading a question and choosing an answer takes a person longer than that.

Registrations only.

#### No graphics card

The browser draws its graphics in software instead of using a graphics card. That is normal for a server or a virtual machine, where most bots run.

Who else does this: people on a virtual or remote desktop, and office computers with a missing or broken graphics driver.

Registrations and project entries.

#### Automation tool recognised

A second opinion from BotD, an open source bot detection library that runs in the browser next to our own checks. It looks for the traces that automation tools and headless browsers leave behind and, when it finds one, names the tool it believes is in use. In **Latest flagged sessions** the name is shown on the signal, for example **Automation tool recognised: Headless chrome**. **Unknown** means it found traces of automation but could not tell which tool.

It often comes together with **Browser reports automation** or **Headless browser**, because it reads some of the same markers. When it comes alone it has seen something our own checks do not look at.

Who else does this: this is not measured yet. Some of its checks are guesses about what an ordinary browser looks like, so unusual browsers, browsers built into other apps and heavily customised browsers may raise it. It is shown as a weak signal until we know how often that happens.

> BotD does not recognise browsers that are built to hide automation, and it does not recognise AI agents that use an ordinary browser. A registration without this signal can still be automated.

> When BotD does not answer in time the page goes on without it and nothing is recorded for it.

Registrations and project entries.

#### Window larger than screen

The browser window is bigger than the screen the browser says it is running on. On a real computer a window fits on the screen. A headless browser has no real screen: it makes up a small one and is then often told to open a larger window, so the two do not match.

It is not checked on phones and tablets.

Who else does this: someone who has stretched one browser window across two monitors.

> A headless browser left at its default window size, or set up to report a matching screen, does not raise this.

Registrations and project entries.

#### Browser name mismatch

Every browser tells its name twice: once to the web server with the request and once to the page itself. Normally the two are identical. Software that pretends to be another browser often changes one and forgets the other.

Who else does this: some privacy extensions and the "request desktop site" option of mobile browsers.

Registrations and project entries.

#### No browser details

The request arrived without the details the page always sends along. That happens when something calls the server directly instead of using the page.

Who else does this: a browser still showing an old copy of the page from before this feature was released. Expect some of these for a few days after a release.

Registrations and project entries.

### Which combinations matter

- **Hidden instruction followed** An AI agent read the page and obeyed it. Nothing else needed.
- **Hidden field filled** without the instruction: a form filling script.
- **Browser reports automation**, **Headless browser** or **Automation tool recognised**, often with **Answered instantly** and **Text without typing**: a scripted browser.
- **Text without typing** alone, or with **Scripted typing or clicks**: almost always a person whose browser filled in the form.
- **No graphics card** alone: most likely a person on a virtual desktop.
- **Window larger than screen** alone: a headless browser that hides its other traces, or a person with a window across two monitors. Look at the IP address and at what the panelist did next.
