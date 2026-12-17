# Pip-Board

**User guide.**

Pip-Board is an Android app. You write rules about notifications. When a notification matches a rule, Pip-Board does what the rule says.

**In short**

- Pip-Board reads the notifications on your phone.
- Your rules say what to do: read it aloud, pin it, remind you, play a tone, or do nothing.
- Everything stays on your phone. There are no accounts, no network access and no analytics.
- It needs Android 13 or newer.

---

## How these pages are written

- Each page starts with an **In short** box.
- Steps are numbered. Do them in order.
- Button names and setting names are in **bold**, exactly as they appear in the app.
- Words that mean one thing in Pip-Board are listed in the [Glossary](glossary.md).

---

## The pages

| Page | What it covers |
|---|---|
| [Getting started](getting-started.md) | Install, permissions, your first rule |
| [Rules](rules.md) | What a rule can match and what it can do |
| [The Board](board.md) | Where matched notifications show up, pinning, the widget |
| [Read aloud](read-aloud.md) | Having notifications spoken, and writing your own wording |
| [Study](study.md) | Flashcard decks and review |
| [Settings](settings.md) | Every setting and what it changes |
| [FAQ](faq.md) | Common problems, such as "my rule did not run" |
| [Glossary](glossary.md) | Short meanings for the words used in these pages |
| [Privacy policy](privacy.md) | What Pip-Board reads and stores |

If something does not work, start with the [FAQ](faq.md).
Most problems come from one of three causes: the order of your rules, a per-rule switch that is off, or a notification type that rules ignore by default.

---

## What Pip-Board does

**Rules.** A rule matches notifications by app, channel, category or text. You can match plain text, an exact phrase, or a pattern (regex). You can combine matches with AND, OR and NOT.

**Branches.** One rule can have several branches. Each branch checks a condition and does its own action. The branch name appears on the Board, so you can see which one ran.

**Priority.** Rules run from the highest priority to the lowest. The first rule that matches and acts stops the search. Put specific rules above broad ones.

**The Board.** Every matched notification is listed here. A pinned notification stays on the Board until you clear it in Pip-Board. A home screen widget shows the same list.

**Read aloud.** Pip-Board can speak a notification. You choose which parts to read, or write your own wording. For example, `Code is {text:\d{6}}` speaks only the six digits.

**Reminders.** A reminder repeats a notification. You set the gap between repeats, how many repeats, the sound, and whether it keeps going after you swipe the original away.

**Hourly chime.** Optional. It says the time, or beeps the hour. You can set quiet hours.

**Study.** Flashcard decks. You import cards from a file or paste them. Pip-Board schedules each card for review.

**Tones.** You can pick the sound Pip-Board plays for an app. Use a built-in tone or your own sound file. A screen called **Quiet your apps** shows which apps still play their own sound too.

---

## Status

Pip-Board is in pre-release.

Finished and in daily use:

- Board, Rules, Settings and the home screen widget
- Study flashcards

Built but switched off in this release:

- Tasks. The **TASKS\*** tab opens a locked screen.

Removed:

- The Pomodoro timer from early development builds.

---

## Privacy

- Pip-Board has no network permission, so it cannot send data off your phone.
- Notification content is kept in the app's private storage.
- You can erase it at any time in Settings.
- Backups are saved where you choose. They contain only your own data.
- There is no analytics, tracking or advertising.

Full details: [Privacy policy](privacy.md).

---

*This repository holds documentation only.*
