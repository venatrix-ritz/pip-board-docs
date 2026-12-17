# Rules

**In short**

- A rule is called a **policy** in the editor. It has a **trigger**, some **branches**, and an optional **ELSE**.
- The trigger says which apps the rule looks at.
- Each branch has conditions and an action. The first branch whose conditions all match runs.
- If no branch matches, the ELSE runs.
- Rules run from highest priority to lowest. By default, the first rule that matches and acts stops the rest.

---

## What a rule looks like

```
> POLICY  "Messages"
> TRIGGER  app ∈ { Messages }
  > BRANCH  "Sam"
    > MATCH  title is "Sam"
    > DO     speak
  > BRANCH  "Work"
    > MATCH  text contains "ticket"
    > DO     remind 15m×3, speaks
> ELSE
    > NO ALERT
```

How to read it:

1. **TRIGGER** picks the apps. Here it is one app, Messages.
2. Branches are checked in order. The first branch whose conditions match wins.
3. If no branch matches, the **ELSE** runs.

To change a branch, tap its name. You can rename it, move it up or down, or delete it.

### The rules list

At the top of the list you see how many policies you have, how many are active, and how many matches they have made.

Each card says what its rule does. For example:

`DISCORD · speaks · reminds every 5 min ×3 (no speech)`

Tap a card to open the rule. The **POLICY** sheet has these items:

- **duplicate**: opens an unsaved copy named "<name> copy". If that name is taken, it is "<name> copy 2", then "copy 3", and so on.
- **delete policy**
- **enabled**: a switch for the whole rule.
- **advanced**: the capture switches (see [Per-rule capture switches](#per-rule-capture-switches)).

A **CHECKS** list under the branches warns you about problems it can see:

- A branch with no conditions. It matches everything, so the steps after it can never run.
- An earlier rule that already claims the same apps. Your rule can never run.
- A catch-all rule left at the default priority.

If you leave the editor with unsaved changes, Pip-Board asks first. You can choose **SAVE**, **DISCARD** or **KEEP EDITING**.

### Start a new rule

Tap **ADD RULE**. A sheet called **START FROM** offers these presets:

| Preset | What you get |
|---|---|
| **speak everything from an app** | Reads app name, title and text. Priority -100, so specific rules for the same app are checked first. |
| **silence an app** | No alert for that app. Priority -100. |
| **speak only from a person** | One branch that reads aloud when the title matches a name. |
| **remind me until I deal with it** | Speaks, repeats every 15 minutes, and stays pinned until you handle it. |
| **blank** | Empty rule. |

You can also start from a real notification:

1. On the Board, in DATA STREAM, long-press the notification so it is the only one selected.
2. Tap **new rule from this** (⊕).
3. The rule opens with that app. It is named "<app> Policy" ("<app> Policy 2" and up if the name is taken). It has one branch that speaks notifications with that title.

---

## Triggers

The trigger is a list of apps.

- Pick one or more apps.
- Leave it empty to match every app.

An empty trigger plus a broad branch makes a catch-all rule. See [Priority and order](#priority-and-order) to keep a catch-all from blocking your other rules.

---

## Conditions

A branch holds one or more conditions. **All of them must be true** for the branch to match.

### Content

This condition looks at the text of the notification. You choose which fields to look at:

| Field | What it usually holds |
|---|---|
| Title | Sender name, subject line, or a heading set by the app |
| Text | The message body. This is the main line you see. |
| Subtext | A second line. For example an account name, folder or category. |
| Big text | The expanded body, when the notification has one |

Title and text are checked by default.

There are three matching modes. All of them ignore upper and lower case.

- **Contains**: the field includes your text. This is the default.
- **Exact**: the whole field must equal your text.
- **Regex**: a full regular expression (a text pattern). If the pattern is not valid, it never matches. The rule keeps working and nothing crashes.

A condition passes if **any** selected field matches. If you tick title and text, either one may contain your text.

**Negate** turns "contains" into "does not contain". To ignore one kind of message: match the app, negate a content condition, and the branch runs for everything except what you named.

### Channel

This condition matches the notification channel the app posted to. Channels are the groups you see in an app's Android notification settings.

Channels are stable. Message text changes, but the channel name usually does not. Use this when an app separates its own traffic into channels.

### Category

This condition matches Android's own label for the notification, such as message, email, alarm, call or transport.

Apps set the category themselves. Many leave it blank or set it wrongly. Treat it as a hint, not a promise.

### AND, OR and NOT

Conditions can be nested.

- **AND**: all of the group must match.
- **OR**: any one of the group may match.
- **NOT**: reverses a condition.

To match one of several senders:

1. Open a match.
2. Tap **or also** and add another name.
3. The match then reads `title contains any of: Sender · Colleague · Shop`. Each extra name has a ✕ to remove it.

To join two branches that do the same thing, open the lower branch's **BRANCH** sheet and tap **merge into "…"**. The merged branch keeps the upper branch's name.

---

## Actions

### Read aloud

Speaks the notification. You choose which fields to read, or write your own wording. See [Read aloud](read-aloud.md).

### Remind

Pins the notification and alerts again on a schedule.

| Option | What it means |
|---|---|
| **every (min)** | Minutes between repeats |
| **repeats** | How many repeats before it stops. Set **0** to repeat until you deal with it. The DO line then says "until handled". |
| **pick tone** | The sound for each repeat, or **silent** |
| **vibration** | A named vibration pattern |
| **says** | What the reminder speaks. See below. |
| **keep pinned** | The reminder survives being swiped away. It comes back until you deal with it in Pip-Board. |

**says** has three choices:

- **same as alert** (the default for a new reminder): the reminder reads what the first alert reads, and follows it when you change it. If the first alert does not speak, the reminder reads the app name, title and text.
- **custom**: the reminder has its own read-aloud settings.
- **nothing**: the reminder does not speak.

The collapsed DO or ELSE line shows the reminder in short form. For example:

- `speak · remind 5m×3, speaks, pinned`
- `remind 5m×3, no speech`

A `!!` before the line is a warning. It means one of two things:

- the reminder makes sound without speaking while the first alert does speak, or
- the reminder is silent and also says nothing.

The Actions sheet says which one.

A normal notification disappears when you swipe it away. A persistent reminder does not. That is the main reason Pip-Board exists.

### No alert (silence)

Pip-Board does nothing with the notification. There is no speech, pin or reminder. The original notification stays where it is.

This is different from having no action. A branch with **no alert** still **counts as a match**. That stops the search, so lower-priority rules and catch-all rules never see that notification. You can use this to carve one sender out of a broad rule:

```
> POLICY  "Email"          priority 0
  > BRANCH "Newsletters"  → NO ALERT
  > ELSE                  → read aloud
```

---

## Priority and order

Every rule has a **priority** number. Rules are checked from the highest number to the lowest.

By default, the first rule that matches and acts stops the search.

Follow this habit:

- Specific rules (one sender, one keyword) stay at the default priority, **0**.
- Catch-all rules (a whole app, no content condition) get priority **-100**. They are checked last.

**Why this matters.** Two rules with the same priority are ordered by their internal ID. That is the order you created them in. A broad rule that you made early can block a specific rule that you made later, with no warning. If a rule looks right but never runs, check this first.

A rule that matches but ends up with no real action is skipped. It does not stop the search. An empty branch cannot swallow a notification by accident.

---

## Per-rule capture switches

Each rule has four switches. They are under **advanced** in its POLICY sheet. They decide whether the rule is allowed to see certain kinds of notification. **All four are off by default.**

| Switch | Off (default) | On |
|---|---|---|
| **Capture ongoing** | Ignores ongoing notifications | Sees media players, navigation, downloads and foreground services |
| **Capture silent** | Ignores low-importance notifications | Sees anything Android marked as silent |
| **Capture summaries** | Ignores group summaries | Sees roll-up headers such as "5 new messages" |
| **Capture loading bar** | Ignores notifications that show a progress bar | Sees downloads and other progress notifications |

These kinds of notification are noisy. Media players repost every few seconds. Group summaries have no real content of their own.

### Empty summaries are always dropped

One case ignores the **Capture summaries** switch. A group summary that has no content of its own is always dropped. It has no per-item lines. It holds only an app name or an account address.

There is nothing useful to read from it. Before this filter existed, such a notification could match a rule and be spoken as just the app name.

---

## Repeats

Apps post the same notification many times. They do it for every message in a thread, and for every progress update. Pip-Board filters these so that a rule does not run again and again for one event.

How it decides:

- A repost with unchanged content counts as the **same event**. The Board entry updates. Actions do not run again. The rule's match count does not go up.
- A repost with changed content counts as a **new event**. A new message in the thread is an example.

Two more guards catch reposts that the content check would miss:

- A **one-second window** that absorbs rapid updates.
- A **23-hour record** that recognises a repeat even if the notification's identity changes between posts.

Clearing a notification from the Android notification shade counts as dealing with it. The next repost after that is a fresh event. It acts normally.
