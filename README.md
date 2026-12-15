<p align="center"><img src="zanr-roundel.png" width="96" alt="ZANR"></p>

# ZANR · case organiser for litigants in person

> [!IMPORTANT]
> **ZANR is not legal advice.** It organises your papers. It does not give legal advice, assess your case or tell you what to do, and it is not a substitute for a lawyer. For advice, speak to a qualified adviser or an advice service.

If you are representing yourself in a court or tribunal case, you end up with a folder full of orders, letters, statements and deadlines. ZANR keeps that folder in order. It is a single page that you open in your browser, and it keeps three things:

- **a timeline** of the substantial documents sent and received, with who sent each one, when, and what it says;
- **a list of deadlines and dates**, each with the document it comes from, and how many days are left;
- **a map of your case folder**, with every document sorted into a category, and a check that finds new files you have not filed yet.

**Privacy.** Everything stays on your device. The page has no server, no account and no tracking, and it makes no network connections: the typefaces and logo are built into the file. Your case file and your documents never leave your folder.

---

## Step-by-step guide

ZANR works in any modern browser. In **Chrome** or **Edge** it saves straight into your case folder. In **Safari** or **Firefox** you save a fresh copy of your case file and put it back in the folder yourself (see [Using Safari or Firefox](#using-safari-or-firefox)). ZANR also runs in Chrome on Android (see [Status](#status)). The steps below show Chrome.

### 1. Put the page in your case folder

Download `zanr.html` from this repository and save it in the folder where you keep your case documents. Then open it in your browser.

![Start screen](screenshots/01-start.png)

### 2. Open your case folder

Choose **Open my case folder** and pick the same folder. Your browser asks for permission to read and save in it: allow it. If the folder has no ZANR case file yet, ZANR offers to start one. Choose **Start a new case**.

![Starting a new case](screenshots/02-new-case.png)

Next time, the start screen offers to reopen the same folder.

### 3. Fill in the case details

Go to **Case details**. Give the case a short name, its case number or reference, the court or tribunal, the country or legal system, your own name and your role in the case (claimant, defendant, appellant…). The notes box is for anything else you want to keep at hand. Everything is optional and can be changed at any time.

![Case details](screenshots/03-case-details.png)

### 4. Add the people and organisations

Under **Other people and organisations**, choose **Add a person or organisation** for each party on the other side, their representatives, and anyone neutral you deal with, such as a mediation or conciliation service. Choose which side each one is on. Email addresses are optional: they help an AI assistant recognise correspondence if you use one.

The names you add here appear in the **From** and **To** lists when you add a document to the timeline.

![People and organisations](screenshots/04-people.png)

### 5. Set your file categories

Under **File categories**, ZANR starts with a standard set: orders and notices, statements of case, applications, correspondence, disclosure and evidence, witness statements, hearing documents, money claimed, your notes and drafts, and other. You can:

- **rename** a category by typing over its name (files already in it move with it);
- **add** a category by typing a name in the last box and choosing **Add**;
- **remove** a category that no file uses yet (the button is greyed out while files use it).

![File categories](screenshots/05-categories.png)

### 6. File your documents

Go to **Files** and choose **Check the folder for new files**. ZANR lists every file in the folder that is not in the map yet. For each one, choose a category or **Leave out of the map** (useful for copies and superseded drafts), add a short description if you like, then choose **Add to the map**.

![Checking the folder for new files](screenshots/06-check-folder.png)

Run the check again whenever new documents arrive. It also warns you about files that have been moved or renamed. To change a file's category or description later, choose **Edit** next to it.

![File details](screenshots/07-file-details.png)

### 7. Add documents to the timeline

Go to **Timeline** and choose **Add a document**. Enter the date it was sent or received (and the time, if you know it), who it was from and to, what the document is, and what it says or orders. Link it to its file in your case folder.

The timeline is for documents that were actually sent or received: orders and notices from the court or tribunal, statements of case, applications and replies, disclosure, witness statements, schedules of loss, hearing bundles. Routine emails and your own drafts stay off. Tick **Without prejudice** for settlement correspondence, which must never be shown to the court or tribunal.

![Adding a document](screenshots/08-add-document.png)

### 8. Add deadlines and dates

Go to **Deadlines** and choose **Add a deadline or date**. Enter the date (and the last day, if it is a span of days), what is due or happening, and the document and paragraph the date comes from. Tick **This is a date to remember, not a deadline** for things like a hearing window. When something is done, open it and tick **Done**: it moves to **Past and done**, so you keep a record.

![Adding a deadline](screenshots/09-add-deadline.png)

### 9. Save

Press **Save** (or Ctrl+S, Cmd+S on a Mac). The header shows **Unsaved changes** until you do. Your case is saved in `zanr-case.json` in your case folder, and each save keeps the previous version in a `zanr-backups` folder next to it.

### Using Safari or Firefox

Safari and Firefox cannot save straight into a folder, so ZANR works slightly differently there. The start screen offers **Open my case file** and **Start a new case** instead.

- Everything else works as above: the timeline, deadlines, files and case details. **Check the folder for new files** asks you to pick your case folder, then lists the new files as usual.
- **Save a copy** downloads an updated `zanr-case.json`. Put it back in your case folder in place of the old one.
- Documents cannot be opened from the file list, and no automatic backups are kept, so keep the previous copy of your case file if you want one.

---

## Day to day

| | |
|---|---|
| ![Timeline](screenshots/10-timeline.png) | ![Deadlines](screenshots/11-deadlines.png) |
| **Timeline.** Every document, month by month, with a search box. | **Deadlines.** What is coming up, how many days are left, and where each date comes from. |

![Files](screenshots/12-files.png)

**Files.** Your whole case folder, sorted into your categories. Select a file name to open it.

<p>
<img src="screenshots/13-phone-timeline.png" width="260" alt="Timeline on a phone">
<img src="screenshots/14-phone-deadlines.png" width="260" alt="Deadlines on a phone">
</p>

The case shown in all screenshots is fictional.

## Status

Version 0.1. Tested in Chrome on a computer. Chrome on Android supports saving into a folder, but ZANR has not yet been tried on a real phone: reports are welcome.

**With an AI assistant.** A companion set of skills, which lets an AI assistant read new documents and propose timeline entries, deadlines and file categories for you to approve, is in preparation. It uses the same case file, so you can switch between the two freely.

## Feedback

Open an issue in this repository to report a problem or suggest an improvement. Please do not post details of your own case.

## Licence

ZANR is licensed under the [Apache License 2.0](LICENSE). The ZANR name and logos are not covered by the licence: see [NOTICE](NOTICE).

The page bundles two typefaces, Source Serif 4 and JetBrains Mono, both under the SIL Open Font License 1.1 (texts in `licenses/`).

---

<p align="center"><img src="screenshots/15-mockup.png" alt="ZANR on a laptop and a phone"></p>
