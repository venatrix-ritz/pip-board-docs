# Settings

Settings opens on a short list. The **App Active** switch and the permission status sit at the top;
everything else is grouped into the screens below. Each row on the list shows the screen's current
state in one line.

| Setting | Default | What it does |
|---|---|---|
| **App Active** | On | The master switch. Off means nothing is captured, no reminders fire, no chimes play and the earbud keep-awake stops. The app stays installed and your rules stay intact — it just stops acting. |

There are no global capture filters here. Whether a rule sees ongoing, silent, or summary
notifications is decided **per rule**, in the rule's own policy settings — see
[Rules](rules.md#per-rule-capture-toggles).

---

## Permissions

A live status of notification access, full-screen alarms and drawing over other apps, with a
shortcut into the relevant system screen for anything missing. If notification access gets revoked —
which Android sometimes does silently after an update — this is where it shows up.

---

## Sound

### Read aloud

| Setting | Default | What it does |
|---|---|---|
| **TTS Engine** | System default | Which speech engine reads notifications. See [Read aloud](read-aloud.md) |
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
| **Quiet Hours Start / End** | The hours during which the chime stays silent |
| **Dit / Dah Length** | Short and long tone durations, in milliseconds (beep mode) |
| **Gap Between Tones** | Silence between tones, in milliseconds (beep mode) |

In beep mode the hour is encoded in the tones: one long tone (a low A) per five hours, then one
short tone (a higher E) for each hour remaining. Eight o'clock is one long and three short; noon is
two long and two short.

---

## Alarms & Reminders

### Alarms

| Setting | Default | What it does |
|---|---|---|
| **Alarm Snooze Length** | 5 min | How long Snooze postpones a task alarm |
| **Snooze Unanswered After** | 10 min | How long an alarm rings with no answer before it snoozes itself |
| **Repeating Alarm Tone** | Default | Alarm sound for repeating tasks |
| **Repeating Alarm Vibration** | On | Whether those alarms vibrate, and with which pattern |

*These appear only in builds with Tasks or Routines, since full-screen alarms belong to those
features.* Notification reminders repeat on each rule's own interval instead.

### Reminders

| Setting | Default | What it does |
|---|---|---|
| **Sync Reminders** | On | Batches active repeating reminders onto a shared schedule so they arrive together in one burst rather than scattered across the hour. Off, each reminder runs on its own clock. |

Sync only considers reminders that are actually live. A rule that hasn't caught anything doesn't
affect the schedule.

When it's on, reminders land on whole clock positions for their interval — a 15-minute reminder
arrives at :00, :15, :30 or :45 — so a burst is predictable rather than tied to whenever the first
one happened to fire. A newly created reminder always waits at least five minutes, so it can't go
off almost immediately just because it was made just before a boundary.

---

## Appearance

| Setting | Default | What it does |
|---|---|---|
| **Interface Style** | Terminal | Terminal or Datapad |
| **Aurebesh Mode** | Off | Renders all interface text in Aurebesh |
| **Theme Colour** | Phosphor green | Green, amber, white, cyan, red, magenta or violet; applies to the widget and full-screen alarms too. Datapad adds an **Accent Colour** |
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

It's stored in the app's private folder, which Android deletes when an app is uninstalled — so it
protects you from mistakes *inside* the app, not from uninstalling it. For copies that outlive the
install, use **Backup All Data** and save somewhere of your own. It never overwrites a good backup
with an empty one: if the app's data looks empty but the last backup wasn't, it skips that run.

### What's in a backup

Rules, private tasks, task groups and task history, reminders, flashcards and your settings.
Captured notifications and the tones set on groups are not included.

Backups are plain readable JSON — you can open one in a text editor to check what it contains.
Restoring **replaces** your current data rather than merging, so export first if you want to keep
what you have.

---

## Quiet your apps

For each app Pip-Board plays its own tone for, this screen lists its notification channels and how many
still make a sound. Tap an app to expand it, then **OPEN** a channel to reach that channel's own Android
settings and turn its sound off, so Pip-Board's tone plays alone. **ALL OF THIS APP'S SETTINGS** opens
the app's whole notification page. This screen only reads other apps; it changes nothing in them.

**Pip-Board tone for this app** sets the tone Pip-Board plays for that app. **PICK A SOUND** opens the
system sound picker (built-in tones and sound files on the phone); the pick plays for new notifications
and for reminder repeats instead of the app's category tone. **RESET** goes back to the category tone.
A named person's or group's tone still wins over an app's tone.

---

## Channel control

Optional and off by default. Channel control lets Pip-Board turn off the sound of the apps it plays itself, and
set a tone on a few apps' notification channels, so you hear one sound instead of two. It changes only
notification sounds and buzzes, never the notifications themselves, and Pip-Board remembers each original
sound.

Android only allows these changes after a one-time setup from a computer: with USB debugging allowed and the
phone connected, run the command shown on the screen once (**COPY COMMAND** copies it). Pip-Board does not
run it for you. The screen shows whether the setup was found.

**To undo:** turn the switch off first, which puts every original sound back, then run the second command on
the screen to remove the link. The setup is also offered as an optional last step of the setup walkthrough
(**Run Setup Again** under About).

---

## About

Version number, links to this documentation and the privacy policy, **Run Setup Again** (shows the
setup walkthrough on next launch) and the open-source licenses.

---

## Danger Zone

| Action | What it does |
|---|---|
| **Delete Captured Notifications** | Permanently removes all captured notifications and their post log; rules, tasks and settings stay |
| **Reset All Settings** | Returns every setting to default and shows setup again; rules untouched |

Both ask for confirmation first.
