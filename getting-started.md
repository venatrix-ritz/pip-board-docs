# Getting started

**In short**

- You need Android 13 or newer.
- Install the APK, then give Pip-Board three permissions. Do them in the order below.
- After that, make one rule with the **ADD RULE** button.

---

## 1. Install

1. Install the APK.
2. Open Pip-Board once.

The first launch shows a short setup walkthrough. It asks for the same permissions as the steps below.
You can run it again later: **Settings**, then **About**, then **Run Setup Again**.

---

## 2. Permissions

Do these in order. Android makes notification access harder to grant for apps installed from a file, so the order matters.

### Step 1. Allow restricted settings

You must do this first. If you skip it, the switch in step 2 is greyed out and Android does not say why.

1. Open Android **Settings**.
2. Tap **Apps**, then **Pip-Board**.
3. Tap the **⋮** menu at the top right.
4. Tap **Allow restricted settings**.

### Step 2. Grant notification access

This is the main permission. Pip-Board cannot see notifications without it.

1. Open Android **Settings**.
2. Tap **Notifications**, then **Special app access**, then **Notification access**.
3. Switch on **Pip-Board**.

### Step 3. Allow notifications

Android asks you to allow **Post notifications**. Tap allow.

Pip-Board uses this to alert you about reminders. Without it, pinned items still appear on the Board but cannot alert you.

### Optional: audio files

**Read media audio** lets Pip-Board play a sound file that you pick as a tone. Skip it if you only use the phone's built-in tones.

### Exact alarms

The hourly chime and reminder repeats use exact alarms. If Android has not allowed them, a row called **Exact alarms** appears at the top of Settings. Tap it to allow them in Android's settings.

---

## 3. Check that it works

1. Open Pip-Board. The first screen is the Board.
2. Look at the top of the Board.

- If you see a banner that says **GRANT NOTIFICATION LISTENER ACCESS**, access is off. Tap **FIX**. It opens the right Android screen.
- If there is no banner, Pip-Board is connected.

Android sometimes turns notification access off after an app update, without telling you. This banner is where you will see it.

---

## 4. Make your first rule

**Goal:** read messages from one person aloud. Say nothing for everyone else.

1. Tap **Rules** at the bottom.
2. Tap **ADD RULE**.
3. Under **START FROM**, tap **speak only from a person**.
4. Open the **TRIGGER** line and pick the messaging app.
5. Open the branch. In its condition, type the person's name. The condition checks the notification title, which is where chat apps put the sender's name.
6. The branch already reads aloud. Leave it as it is.
7. Save the rule.

**Test it:** ask someone to send you a message, or send one from another device.

- A message from that person is spoken.
- A message from anyone else in the same app is not spoken. They do not match the branch, and this rule has no fallback.

### Add a fallback (optional)

The **ELSE** line at the bottom of a rule runs when no branch matched.
Use it for a quieter action. For example, pin the message to the Board without speaking it.

---

## Where to go next

- [Rules](rules.md): everything a rule can match and do
- [The Board](board.md): what happens to a notification after it matches
- [FAQ](faq.md): what to check when a rule does not run
