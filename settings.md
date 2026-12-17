# Settings

**In short**

- Settings opens on a short list. Each row shows its current state in one line.
- The **App Active** switch and the permission status are at the top.
- Everything else is grouped into the sections below.
- Defaults are in the tables. If a setting confuses you, **Reset All Settings** (Danger Zone) puts them all back.

| Setting | Default | What it does |
|---|---|---|
| **App Active** | On | The master switch. Off means nothing is captured, no reminders fire, no chimes play and the earbud keep-awake stops. The app stays installed and your rules stay intact — it just stops acting. |

There are no global capture filters here. Whether a rule sees ongoing, silent, or summary
notifications is decided **per rule**, in the rule's own policy settings — see
[Rules](rules.md#per-rule-capture-toggles).

---

## Permissions

A status banner at the top of Settings. It appears only when something is missing.

- It lists **notification access** and **exact alarms**. The hourly chime and reminder repeats need exact alarms.
- Tap a row to open the matching Android screen.
- Android sometimes turns notification access off after an update. This is where you will see it.
- Builds that include alarms also list full-screen alarms and drawing over other apps.

---

## Sound

### Read aloud

| Setting | Default | What it does |
|---|---|---|
| **TTS Engine** | System Default (Follow Phone) | Which speech engine reads notifications: the phone's default, Google Speech Services or Samsung Text-to-Speech. See [Read aloud](read-aloud.md) |
| **Bluetooth Only** | Off | Speak only while a Bluetooth audio device is connected |
| **Skip Links** | On | Says "link" instead of reading a web address out |
| **Speak Verification Codes** | On | Off, you hear that a code arrived but not its digits |

### Earbuds

| Setting | Default | What it does |
|---|---|---|
| **Keep Earbuds Awake** | Off | While Bluetooth audio is connected, loops a tone too low to hear, so earbuds do not sleep and cut off the start of a sound. It uses battery, other apps see media playing, and the volume keys control media volume |

### Hourly chime

Off by default. When on, marks the top of every hour.

| Setting | What it does |
|---|---|
| **Chime Mode** | *Speak current time* reads the time aloud; *Beep the hour* plays it as tones |
| **Quiet Hours Start / End** | The hours during which the chime stays silent. The default is 22 to 8, and the window can wrap past midnight |
| **Dit / Dah Length** | Short and long tone durations, in milliseconds (beep mode, under *Advanced — Morse timing*) |
| **Gap Between Tones** | Silence between tones, in milliseconds (beep mode) |

How beep mode counts the hour:

- One **long** tone (a low note) for every five hours.
- Then one **short** tone (a higher note) for each hour left over.

Examples: 8 o'clock is 1 long and 3 short. Noon is 2 long and 2 short.

---

## Alarms & Reminders

### Alarms

| Setting | Default | What it does |
|---|---|---|
| **Alarm Snooze Length** | 5 min | How long Snooze postpones a task alarm |
| **Snooze Unanswered After** | 10 min | How long an alarm rings with no answer before it snoozes itself |
| **Repeating Alarm Tone** | Default | Alarm sound for repeating tasks |
| **Repeating Alarm Vibration** | On | Whether those alarms vibrate, and with which pattern |

*These do not appear in the release build, since full-screen alarms belong to Tasks, which are switched off.*
Notification reminders repeat on each rule's own interval instead.

### Reminders

| Setting | Default | What it does |
|---|---|---|
| **Sync Reminders** | On | Batches active repeating reminders onto a shared schedule so they arrive together in one burst rather than scattered across the hour. Off, each reminder runs on its own clock. |

Sync only counts reminders that are running now. A rule that has not caught anything does not affect it.

When Sync Reminders is **on**:

- A reminder whose gap divides an hour lands on clock positions. The gaps that do this are 1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30 and 60 minutes.
- Example: a 15-minute reminder arrives at :00, :15, :30 and :45.
- A new reminder always waits at least 5 minutes first. It cannot go off at once just because you made it just before a boundary.
- A gap that does not divide an hour, such as 7 minutes, repeats 7 minutes after the last one.

When it is **off**, each reminder runs from its own start time.

---

## Appearance

| Setting | Default | What it does |
|---|---|---|
| **Interface Style** | Terminal | Terminal, Datapad or Material. Material uses plain system fonts and the phone's own colours, light or dark with the system, and has no colour picker |
| **Aurebesh Mode** | Off | Renders all interface text in Aurebesh |
| **Theme Colour** | Phosphor green | Green, amber, white, cyan, red, magenta or violet, or a custom colour; applies to the widget too. Datapad calls it **Primary Colour** and adds an **Accent Colour**. Not shown in Material |
| **Use 24h Format** | Off | 12- or 24-hour time throughout the app |

---

## Backup & Restore

| Action | What it does |
|---|---|
| **Auto-Backup** | On by default. Saves a restore point to the device once a day, keeping the last 7 |
| **Backup All Data** | Writes a `.json` file wherever you choose |
| **Restore All Data** | Checks that the file is a Pip-Board backup (not an unrelated file, not from a newer app), then asks before replacing your rules, private tasks, reminders, and any task groups, task logs or flashcard decks the file holds. The replace is one step: if it fails, nothing changes. Shared tasks and the notification feed are not touched |

### Auto-backup

Once a day, Pip-Board writes a full backup to its own folder on your device and keeps the last
seven, so there's always a recent restore point without having to remember to make one.

Where it is stored: the app's private folder. Android deletes that folder when you uninstall the app.

- So it protects you from mistakes **inside** the app.
- It does not protect you from uninstalling.
- For a copy that survives uninstalling, use **Backup All Data** and save the file somewhere of your own.

It never replaces a good backup with an empty one. If your data looks empty but the last backup was not, it skips that run.

### What's in a backup

Rules, private tasks, task groups and task history, reminders, flashcards and your settings.
Captured notifications and the tones set on groups are not included.

Backups are plain JSON text. You can open one in a text editor to check what is in it.

Restoring **replaces** your current data. It does not merge. Make a backup first if you want to keep what you have now.

---

## Quiet your apps

Goal: hear one sound instead of two. Pip-Board plays its own tone for an app. The app may also play its own sound. This screen helps you turn the app's sound off.

For each app, the screen lists its notification channels and how many still make a sound.

1. Tap an app to open it.
2. Tap **OPEN** next to a channel. This opens that channel's Android settings.
3. Turn that channel's sound off.

**ALL OF THIS APP'S SETTINGS** opens the app's whole notification page.

This screen only reads other apps. It changes nothing in them.

**Pip-Board tone for this app**

- **PICK A SOUND** opens Android's sound picker. It lists built-in tones and sound files on the phone.
- Your pick plays for new notifications and for reminder repeats. It replaces the app's category tone.
- **RESET** goes back to the category tone.
- A named person's or group's tone beats an app's tone.

---

## Channel control

Optional. Off by default.

What it does: it turns off the sound of apps that Pip-Board already plays a tone for. It can also set a tone on a few apps' notification channels. You hear one sound instead of two.

- It changes only sounds and buzzes. It never changes the notifications themselves.
- Pip-Board remembers each original sound.

**Setup (one time, from a computer)**

Android only allows this after a setup step on a computer.

1. Allow USB debugging on the phone.
2. Connect the phone to the computer.
3. Run the command shown on the Channel control screen. **COPY COMMAND** copies it.

Pip-Board does not run it for you. The screen shows whether it found the setup.

**To undo**

1. Turn the Channel control switch off. This puts every original sound back.
2. Run the second command shown on the screen. This removes the link.

The setup is also offered as an optional last step of the setup walkthrough. To see it again: **Run Setup Again** under About.

---

## About

- The version number
- Links to this documentation and the privacy policy
- **Run Setup Again**: shows the setup walkthrough on the next launch
- The open-source licenses

---

## Danger Zone

| Action | What it does |
|---|---|
| **Delete Captured Notifications** | Permanently deletes all captured notifications and their post log. Rules, tasks and settings stay. |
| **Reset All Settings** | Puts every setting back to its default and shows setup again. Your rules are not changed. |

Both ask you to confirm first. Deleting notifications cannot be undone.
