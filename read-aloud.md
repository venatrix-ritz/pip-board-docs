# Read aloud

**In short**

- A branch can speak a notification using your phone's text-to-speech.
- You choose what is said in one of two ways: tick fields (**field mode**), or write your own wording (**template mode**).
- The default says the title, then the text.
- Speech never overlaps. Each one waits for the one before it.

---

## Field mode

This is the simple way. Tick the fields you want. Pip-Board reads them in order, with a pause between each.

| Field | Read by default |
|---|---|
| App name | no |
| Title | yes |
| Text | yes |
| Subtext | no |
| Big text (the **Expanded** chip) | no |

With the defaults, a message is spoken like this: *"Sam: Are you home yet"*. That is the title, then the text.

If one field repeats an earlier field (ignoring capital letters), it is read once.

Tips:

- Turn on **app name** when one rule covers several apps and you need to know which app it came from.
- Leave **big text** off unless you want long messages read in full. It is usually the same as the text, only longer.

---

## Template mode

1. Open **custom wording** under the field chips.
2. Write your template.

A template replaces field mode completely. Pip-Board swaps each placeholder for the matching part of the notification.

| Placeholder | What it becomes |
|---|---|
| `{app}` | App name |
| `{title}` | Title |
| `{text}` | Body text |
| `{subtext}` | Subtext |
| `{bigtext}` | Expanded body |

Example template:

```
{title} says {text}
```

It is spoken as: *"Sam says are you home yet"*.

Anything that is not a placeholder is spoken as written:

```
Message from {title}. It says, {text}
```

---

## Pick out part of a field (regex)

A placeholder can hold a pattern. Only the part that matches the pattern is spoken.

```
{placeholder:pattern}
```

Use this for codes and numbers. The pattern ignores capital letters.

| Template | Notification | Spoken |
|---|---|---|
| `Your code is {text:\d{6}}` | "Your verification code is 482910" | "Your code is 482910" |
| `{text:\d+}` | "3 new items, 2 pending" | "3. 2" |
| `{title:^\w+}` | "Sam Wilson" | "Sam" |

What happens in edge cases:

- **Several matches:** all are spoken, one after another. Turn on **Read last match only** to speak just the last one. This helps when a message quotes an old code before the new one.
- **No match:** that placeholder is empty. The rest of the template is still spoken.
- **Invalid pattern:** the whole field is spoken instead. Nothing breaks.

---

## How playback behaves

**Nothing overlaps.** Read-alouds, reminder speech and the hourly chime wait in one line. A notification that arrives mid-sentence waits its turn.

**Your music pauses, then comes back.** Pip-Board takes audio focus only while it speaks, then gives it back.

**Speech engine.** Go to Settings, then Sound, then **TTS Engine**. You can pick:

- *System Default (Follow Phone)*: whichever engine Android uses.
- *Google Speech Services*
- *Samsung Text-to-Speech*

Voice, speed and pitch come from that engine's own settings. In Android, go to **Settings → Accessibility → Text-to-speech output**.

**Links and codes.**

- **Skip Links** is on by default. Pip-Board says "link" instead of reading out a web address.
- **Speak Verification Codes** is on by default. Pip-Board reads 2FA and login codes aloud. If you turn it off, you hear that a code arrived, but not its digits.

**Bluetooth only.** Off by default. If you turn it on (Settings, then Sound), Pip-Board speaks only while a Bluetooth audio device is connected. That includes headphones, earbuds or a car. Notifications that arrive when nothing is connected go to the Board without sound. It checks each notification, so unplugging takes effect at once.

---

## Getting email to read properly

Email apps use the fields in a different way from what you would guess.

| Field | What an email puts there |
|---|---|
| Title | The **sender** |
| Text | The **subject line only** |
| Big text | The subject **and** the body |

If you read title and text, you hear the sender and the subject, and then it stops. It can sound as if the message was cut off.

To hear the whole message:

1. Turn **big text** on.
2. Turn **text** off.

Big text starts with the subject. If **text** stays on, you hear the subject twice. With title and big text, you hear sender, subject and body, each once.

Messaging apps are the opposite. They rarely set big text, and when they do, it repeats the body. Leave big text off for them, or you hear every message twice.

One limit that Pip-Board cannot change: some mail apps cut the body down before they hand it to the notification. This is often about 250 characters. A long email may still end mid-sentence.

---

## Reminders can speak too

A repeating reminder has its own read-aloud setting. You can have a notification read in full when it arrives. Then the reminder can say something shorter each time, or say nothing and only show up.

See **says** in [Rules](rules.md#remind).
