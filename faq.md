# FAQ

**In short**

Find your problem in the list. Each answer is short and has steps.

- [My rule is not running](#my-rule-is-not-running)
- [Something was read aloud that should not have been](#something-was-read-aloud-that-should-not-have-been)
- [It read only the app name](#it-read-only-the-app-name)
- [An email reads only the subject](#an-email-reads-only-the-subject)
- [Something was read twice](#something-was-read-twice)
- [The same notification keeps repeating](#the-same-notification-keeps-repeating)
- [A reminder keeps going after I cleared it](#a-reminder-keeps-going-after-i-cleared-it)
- [Can I stop a notification from showing at all?](#can-i-stop-a-notification-from-showing-at-all)
- [Does anything leave my phone?](#does-anything-leave-my-phone)
- [Notification access keeps turning off](#notification-access-keeps-turning-off)
- [What happened to timers and tasks?](#what-happened-to-timers-and-tasks)

---

## My rule is not running

Check these in order. The first ones are the most common causes.

**1. Is another rule catching it first?**

This is the most common cause.

- Rules run in priority order. The first rule that matches and acts stops the rest.
- A broad rule you made earlier can block a specific rule you made later. Rules with the same priority run in the order you created them.

Fix: set catch-all rules to priority **-100**, so they run last. Leave specific rules at **0**. See [Priority and order](rules.md#priority-and-order).

**2. Is it an ongoing, silent, summary or loading-bar notification?**

Rules ignore all four of these by default.

- Ongoing: media players and navigation.
- Silent: anything Android marked as low importance.
- Summary: "5 new messages" headers.
- Loading bar: downloads.

Fix: open the rule, open **advanced**, and turn on the matching switch.

**3. Is notification access still on?**

Android sometimes turns it off after an app update and does not tell you.

- If it is off, the Board shows a **GRANT NOTIFICATION LISTENER ACCESS** banner. Tap **FIX**.
- The status at the top of Settings also lists what is missing.

**4. Is the rule switched on?**

Open the rule and check **enabled** in its POLICY sheet.

**5. Are your conditions too strict?**

1. Remove conditions until the branch has one loose condition.
2. Check that it runs.
3. Add conditions back one at a time.

Apps put text in surprising fields. Email apps often put the sender in **subtext**. Chat apps sometimes leave the title empty in group chats. To see what an app really sent, open the entry on the Board (DATA STREAM) and expand it.

**6. Is the app hiding the content?**

Some apps replace the text with a placeholder when their own privacy setting is on. Pip-Board reads the real message when one exists. If the app sent no content, there is nothing to match.

---

## Something was read aloud that should not have been

1. Find the entry on the Board. It names the rule and the branch.
2. The cause is usually a catch-all rule with no content condition.

Fix, either:

- Make that rule stricter, or
- Add a more specific rule above it with **no alert** for the case you do not want. A branch with **no alert** still counts as a match, so the catch-all rule never sees that notification.

---

## It read only the app name

This is a group summary. It is the header Android shows above bundled notifications. Many have no text of their own.

- A summary with nothing in it is always dropped now.
- If you still hear one, it has text (such as "5 new messages"). The rule has **Capture summaries** turned on.

Fix: turn **Capture summaries** off for that rule.

---

## An email reads only the subject

Mail apps put the **subject** in the text field. The **subject and body** are in big text.

Fix:

1. Turn **big text** on for that rule.
2. Turn **text** off. Big text already starts with the subject.

See [Getting email to read properly](read-aloud.md#getting-email-to-read-properly).

If it still stops partway through a long email, the mail app cut the body before Pip-Board saw it. This is often at about 250 characters. Pip-Board cannot get the rest.

---

## Something was read twice

Usually **big text** is on for an app that does not need it. Messaging apps leave big text empty, or fill it with the same text as the body. Reading both says it twice.

Fix: turn **big text** off for those rules. Keep it on only for email.

---

## The same notification keeps repeating

Apps repost often. Pip-Board treats a repost with the same content as the same event. It does not run the actions again.

If it repeats anyway, the content changes each time. A download that goes from 41% to 42% is new content on every post.

Fix: for that rule, turn off **Capture loading bar** and **Capture ongoing**. Both are off by default. Progress notifications are then ignored.

If you clear the notification from Android's notification shade, the next post counts as new. That is on purpose.

---

## A reminder keeps going after I cleared it

- Clearing an entry **in Pip-Board** cancels its reminders.
- Clearing the original from Android's notification shade does **not**. This is the point of pinning. A persistent reminder survives a careless swipe.

Fix:

1. Long-press the entry on the Board to select it.
2. Tap **stop reminders**.

The entry leaves DATA STREAM. It stays in today's timeline.

---

## Can I stop a notification from showing at all?

No. Pip-Board reacts to notifications. It cannot stop them. Android does not let one app block another app's notification.

**No alert** only means Pip-Board does nothing with it. To hide it completely, turn it off in the source app, or in Android's notification settings for that app.

---

## Does anything leave my phone?

No. Pip-Board has no network permission, so it cannot send anything anywhere.

- Notifications are stored in the app's private storage.
- You can erase them in Settings.
- Backups go where you choose. They hold only your own data.

---

## Notification access keeps turning off

The usual cause is battery optimisation stopping the listener.

1. Open Android **Settings**.
2. Find the battery settings for Pip-Board.
3. Exclude Pip-Board from battery optimisation.

Pip-Board also has a watchdog. If the listener stops, it alerts you.

Also check that **Allow restricted settings** is still on. See [Getting started](getting-started.md#step-1-allow-restricted-settings).

---

## What happened to timers and tasks?

- The Pomodoro timer from early development builds was removed.
- Tasks are built but switched off in this release. The **TASKS\*** tab shows a locked screen.
- Flashcards are in. See [Study](study.md).
