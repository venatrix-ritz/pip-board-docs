# Study

**In short**

- Study is a flashcard tab. It is the **STUDY** tab at the bottom.
- A deck is a set of cards. Each card has a front and a back.
- You import cards from a file, or paste them in.
- Pip-Board decides which cards are due. You answer, and it schedules the next review.
- There is a daily limit per deck, so a session has an end.

---

## Make a deck

You need cards in a file or as pasted text. Each card is one line: `front,back`.

### Option A. Import a file

1. Open **STUDY**.
2. Tap the menu, then **IMPORT CSV / TSV FILE**.
3. Pick your file.

### Option B. Paste cards

1. Open **STUDY**.
2. Tap the menu, then **PASTE CARDS**.
3. Type a **Deck name**.
4. Paste your cards. Put one card on each line, as `front,back`.
5. Tap **IMPORT**.

### What the importer accepts

- Comma, tab or semicolon between the two columns. It picks the one used on the first line.
- Quoted text, including commas and line breaks inside quotes.
- A header row at the top. It is skipped when the columns are named like *front/question/term/prompt* and *back/answer/definition/meaning*.
- Extra columns after the second are ignored.
- A row without two filled cells is skipped. Pip-Board tells you how many it skipped.

---

## Study a deck

Each deck shows its counts: **CARDS**, **DUE** and **MASTERED**. It also shows **TODAY** progress, such as 5/20.

1. Tap **STUDY** on a deck.
2. Read the front of the card.
3. Tap **SHOW ANSWER**.
4. Tap how well you knew it:

| Button | Meaning |
|---|---|
| **AGAIN** | I did not know it. Show it again in this session. |
| **HARD** | I got it, but it was difficult. |
| **GOOD** | I got it. |
| **EASY** | It was easy. Leave a longer gap. |

Each button shows how long until the card returns. **NOW** means later in this session. **3D** is 3 days. **2MO** is 2 months. **1Y** is 1 year.

A bar shows how many cards are **LEFT**. At the end, **SESSION COMPLETE** shows how many you reviewed and how many to retry.

### Daily goal

Each deck has a **Cards per day** limit. The default is **20**. When you reach it, you see **DAILY GOAL MET**.

- You can stop there.
- Or tap **STUDY ANYWAY** to continue.

**ALL CAUGHT UP** means nothing is due. **NOTHING DUE** means the same, when you open the deck.

### Mastered

A card counts as **mastered** when its next review is 21 days or more away.

---

## Change or remove a deck

Open the deck's menu.

| Item | What it does |
|---|---|
| **EDIT** | Change the deck name or **Cards per day**. |
| **RE-SYNC FROM FILE** | Update the deck from its original file. |
| **DELETE** | Permanently deletes the deck, its cards and your review progress. It asks first. You cannot undo it. |

Flashcard decks are included in **Backup All Data** (Settings). See [Settings](settings.md#backup--restore).
