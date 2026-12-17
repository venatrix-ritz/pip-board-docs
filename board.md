# The Board

**In short**

- The Board is the main screen. Every notification that matched a rule is listed here.
- It has two tabs: **TIMELINE** (today's activity) and **DATA STREAM** (what is still open).
- A **pinned** entry stays until you clear it in Pip-Board. Swiping the original notification away does not clear it.
- A widget on your home screen shows the same list.

---

## How the Board is organised

The Board groups entries in two levels:

1. By **policy**. A policy is a rule.
2. By **branch**, inside that policy.

Here is an example:

```
▼ Email Policy                              ← the rule that matched
    ▼ Sam                                   ← the branch that matched
        Are you home yet              8:14 PM
        Bringing dinner               8:31 PM
    ▼ Default route                         ← no named branch matched
        Receipt from Stripe           7:05 PM
▼ Calendar Policy
    ▼ Default route
        Lock the door                 8:00 PM
```

Tap a policy or branch name to collapse it or open it.

Entries with no branch name go under **DEFAULT ROUTE**. This happens when the rule matched through its fallback. If you see a lot of entries here, a rule may be catching more than you meant it to.

### Order

Both levels use the same order:

1. Pinned entries come first.
2. Then the most recent entries.

A policy that has a pinned entry anywhere inside it goes above a policy without one.

---

## The two tabs

The Board opens on **TIMELINE**. Tap **DATA STREAM** to switch.

### TIMELINE

- It shows today's activity, whether or not you dismissed it.
- It groups entries by hour and by app. Each line shows a count and how many of those were pinned.
- A busy group chat appears as one line with a number, not forty lines.
- It covers today only. It resets at midnight.
- Dismissing an entry does not remove it from the timeline. Only **Delete all** does (see below).

### DATA STREAM

- It shows everything that is not yet dismissed, grouped by policy and branch as described above.
- It shows up to the 200 newest entries.
- The home screen widget shows this list.

---

## Pinning

A pinned entry is one where the rule has a **persistent** reminder. You do not pin by hand. The rule decides.

What pinning does:

- Swiping the original notification away does **not** remove the pin.
- The entry stays on the Board.
- It keeps alerting you on its schedule until you clear it in Pip-Board.

Pinned entries show a pin icon. A collapsed group that contains a pinned entry also shows the icon. This tells you that something is still open inside it.

An entry that is not pinned behaves normally. When you dismiss the original notification, the entry leaves the Board.

---

## Selecting and clearing

### Open an entry

Tap an entry to expand it. An expanded entry has these buttons:

- **COPY** copies its text.
- **CLEAR** stops its reminders and dismisses it. It appears on entries in DATA STREAM.

### Select entries

1. **Long-press** an entry. It becomes selected.
2. Tap other entries to add or remove them. You do not need to long-press each one.

While something is selected, the top bar shows these controls:

| Control | What it does |
|---|---|
| ✕ on the left | Deselects everything. Nothing else changes. |
| ♪ (tone) | Sets a tone for the selected group, channel or server post. Works with one entry selected. Needs [Channel control](settings.md#channel-control) to be set up, so it only appears when Pip-Board can reach that app's channels. |
| ⊕ (new rule from this) | Opens a new rule for the selected entry's app. The rule has one branch that speaks notifications with the same title. Works with one entry selected. |
| ✕ on the right (stop reminders) | Cancels the repeating reminders on the selected entries and dismisses them from DATA STREAM. |

Use **stop reminders** when something keeps alerting you and you are finished with it.

Stopping reminders does not delete the entry. Dismissed entries stay in today's timeline.

### Delete all

When nothing is selected, the top bar has a trash icon called **Delete all**.

1. Tap the trash icon.
2. A confirmation message appears.
3. If you confirm, Pip-Board stops every repeating alert and **permanently deletes every stored notification**. This includes the timeline.

You cannot undo this.

---

## Widget

The widget is called **Pip-Board Alerts** in Android's widget picker.

- It shows your active entries, up to 15, and a count.
- Tap an entry to open the app.
- It has a **Clear All** button. This cancels the reminders and dismisses the entries, like **stop reminders** inside the app.
- It updates whenever the Board changes.

The widget follows your interface style:

- Terminal and Datapad styles use your theme colour.
- The Material style uses the phone's own colours, light or dark to match Android.
