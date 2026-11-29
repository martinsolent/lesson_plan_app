# Lesson Plan Builder

A single-page tool for planning a class as a sequence of timed activities and then running that plan live in the classroom with a built-in lesson timer.

The app is one file, [`index.html`](index.html). There is no build step, no back end and no account: plans are saved in your browser and can be exported as files.

**New to the app? Start with the [video tutorial and step-by-step guide](tutorial.html)** (`tutorial.html`). It has a 2½-minute narrated walkthrough, then a guide that covers planning several classes a week and moving from week to week. In the app, the **Tutorial** button in the toolbar opens it in a new tab.

---

## Contents

- [Lesson Plan Builder](#lesson-plan-builder)
  - [Contents](#contents)
  - [Tutorial](#tutorial)
  - [Quick start](#quick-start)
  - [Starting a new plan](#starting-a-new-plan)
  - [Planning a lesson](#planning-a-lesson)
    - [1. Fill in the header](#1-fill-in-the-header)
    - [2. Build the activity list](#2-build-the-activity-list)
    - [3. Check the time budget](#3-check-the-time-budget)
  - [Planning several classes and weeks](#planning-several-classes-and-weeks)
  - [Running the lesson with the timer](#running-the-lesson-with-the-timer)
    - [Alerts](#alerts)
    - [Teach mode](#teach-mode)
  - [Saving, sharing and printing](#saving-sharing-and-printing)
  - [Activity library](#activity-library)
  - [Tips for teaching with it](#tips-for-teaching-with-it)
  - [Customising the app](#customising-the-app)
  - [Project files](#project-files)
  - [Troubleshooting](#troubleshooting)

---

## Tutorial

Open [`tutorial.html`](tutorial.html) in a browser, or click **Tutorial** in the app's toolbar. It has:

- a narrated video walkthrough of planning and teaching a two-hour class, with captions and a transcript
- a step-by-step guide with screenshots, from filling in the header to running the timer
- worked examples of planning two classes in the same week and moving on to the next week

The video and screenshots are in the [`tutorial/`](tutorial/) folder. Keep that folder next to `tutorial.html` so the page can find them.

---

## Quick start

1. Double-click `index.html` to open it in your browser. It starts with a blank plan. It needs an internet connection to load its fonts and styling.
2. Fill in the header: week, class, module code, session title, class length and start time.
3. Write the learning outcomes.
4. Add activities with **+ Add activity**, and set each one's task, resources and duration.
5. Check that the **Time planned** bar is green.
6. Click **Save plan** to keep a copy.
7. In class, click **▶ Start lesson**, then **Next ▶** as you move through the activities.

---

## Starting a new plan

The app opens with a blank plan: no activities and an empty module code, title and outcomes. The defaults are week 1, class 1, a 2-hour class and a 09:00 start time.

To start another lesson, click **New plan** in the toolbar. After you confirm, it:

- **keeps** the week, class number, class length and start time, which usually carry over to the next lesson
- **clears** the module code, session title, learning outcomes and all activities
- **resets** the lesson timer

Click **Save plan** first if you want to keep the current lesson, because the browser only holds one working plan at a time. To reuse a structure you like, save it as a `.json` file and open it again with **Open plan**. In effect, it becomes your own template.

---

## Planning a lesson

### 1. Fill in the header

| Field | What it's for |
| --- | --- |
| **Week** / **Class** | Week 1–52 and class 1–5. These appear in the title and in exported file names. |
| **Module code** | For example `DES101`. Shown in upper case. |
| **Session title** | A short name for this class. |
| **Class length** | 1, 1.5, 2, 3 or 4 hours. Sets the time budget. |
| **Start time** | Used to work out the clock time for every activity. |
| **Learning outcomes** | What students should be able to do by the end of the class. |

### 2. Build the activity list

Each row in the table is one activity:

- **Timings:** start and end clock times, calculated automatically from the start time and the durations of the rows above. The coloured bar shows which *chunk* the activity belongs to (see [Activity library](#activity-library)).
- **Task:** choose an activity type and edit the description. Changing the type fills in a suggested description and duration, but only where you haven't already edited them.
- **Resource:** always starts empty. Nothing is added for you. Add one or more resources from the dropdown, which become removable chips, or choose **Other…** to type your own.
- **Duration:** 5–90 minutes.
- **Row actions:** ↑ / ↓ reorder, ⧉ duplicate, ✕ delete.

To add an activity, pick a type in the dropdown under the table and click **+ Add activity**. It is added to the end of the list with that type's suggested task text and duration and no resources.

### 3. Check the time budget

The **Time planned** bar compares the total of all durations with the class length:

- **Blue:** time still unallocated ("*n* min left")
- **Green:** exactly on time ✓
- **Red:** over-planned ("*n* min over")

Changes save automatically in your browser as you work.

---

## Planning several classes and weeks

Each class has its own plan, saved as its own file. The browser only holds the plan on screen, so save each class with **Save plan** before you move to the next one. The file name comes from the module code, week and class, so files for different classes never overwrite each other.

**Two classes in the same week**, for example two 2-hour classes in week 1:

1. Plan week 1, class 1 and click **Save plan** → `DES101-week1-class1.json`.
2. Click **New plan**. The week, class number, class length and start time are kept. Everything else is cleared.
3. Change **Class** to 2, type the module code and title again, and adjust the start time.
4. Build the plan and click **Save plan** → `DES101-week1-class2.json`.

If the second class is similar to the first, skip **New plan**: once class 1 is saved, change **Class** to 2, edit what's different and save again.

**The next week:** either click **New plan** and set **Week** to 2 and **Class** to 1, or click **Open plan**, choose last week's file, change **Week** to 2, edit and save. Last week's file isn't changed.

Weeks go from 1 to 52, with up to five classes per week. Keep each module's files in one folder. The names sort into teaching order:

```text
DES101/
  DES101-week1-class1.json
  DES101-week1-class2.json
  DES101-week2-class1.json
  DES101-week2-class2.json
```

On the day, open the file for that class with **Open plan**, then start the timer. Press **■ Stop** at the end of each class, before you open the next plan.

The [tutorial](tutorial.html#classes) walks through this with screenshots.

---

## Running the lesson with the timer

The timer bar sticks to the top of the page while you scroll.

1. Click **▶ Start lesson** when the class begins.
2. The timer counts down the current activity and shows:
   - the activity name and its position (for example "2 of 11")
   - what's **next**
   - **drift**: whether you are *on schedule*, *n min behind* or *n min ahead*
   - the **projected finish** time for the whole lesson
3. Use the controls as the lesson goes:

| Button | Action |
| --- | --- |
| **Next ▶** | Finish this activity and move to the next one. The actual time taken is recorded. |
| **◀ Back** | Return to the previous activity and carry on from where it was left. |
| **Pause** | Pause or resume the countdown. |
| **+5 min** | Give the current activity an extra five minutes. |
| **■ Stop** | Clear the timer. You'll be asked to confirm if the lesson isn't finished. |

The current row is highlighted in the plan table and completed rows are faded out. The timer does **not** move on by itself; you choose when to click **Next**. When an activity runs over, the countdown pulses red and the overrun counts towards drift.

The timer state is saved too, so if you refresh or close the tab by accident it carries on where it was.

### Alerts

Open **🔔 Alerts** to configure:

- **Warn before the end:** 1, 2, 3 or 5 minutes (default 2). The timer turns amber.
- **Chime:** a short sound for the warning and for time's up.
- **Desktop notifications:** a system notification, which is useful when you are presenting slides in another window. The browser will ask for permission the first time.
- **Test alert:** checks that sound and notifications work. Try it before the class starts.

### Teach mode

**⛶ Teach mode** opens a full-screen view designed for a projector or a second screen. It shows a large countdown, the task description, resource chips and what's next. The background changes colour as time runs low.

Keyboard shortcuts in teach mode (these also work with most presentation clickers):

| Key | Action |
| --- | --- |
| `→` or `Page Down` | Next activity |
| `←` or `Page Up` | Previous activity |
| `Space` | Pause / resume (or start, if the timer is idle) |
| `Esc` | Exit teach mode |

---

## Saving, sharing and printing

| Toolbar option | Produces | Use it to |
| --- | --- | --- |
| **New plan** | A blank plan that keeps the week, class, length and start time | Start the next lesson. See [Starting a new plan](#starting-a-new-plan). |
| **Save plan** | A `.json` file, for example `DES101-week1-class1.json` (`module-week1-class1.json` if the module code is blank) | Keep a copy of a plan, back it up or move it to another computer. Save each class to its own file. |
| **Open plan** | Loads a saved `.json` file | Reopen a plan you saved earlier. It replaces the plan currently on screen. |
| **Download HTML ▸ Editable page** | A full copy of the tool with this plan built in | Share a working, editable plan with a colleague. Each copy keeps its own saved state in the browser. |
| **Download HTML ▸ Static plan (read-only)** | A plain HTML table with no scripts | Embed the plan in a website or VLE (for example Moodle or Blackboard). |
| **Tutorial** | Opens [`tutorial.html`](tutorial.html) in a new tab | Watch the video walkthrough and read the step-by-step guide. |
| **Print / PDF** | A clean printout with toolbars and buttons removed | Print a paper copy, or choose *Save as PDF* in the print dialog. |
| **◐** | Switches between light and dark mode | Choose the theme you prefer. |

> **Note:** auto-save uses the browser's local storage. Your plan stays in that browser on that computer, and clearing site data deletes it. Use **Save plan** to keep a permanent copy. The browser holds one working plan at a time, so save each lesson to its own file before you start the next one.

---

## Activity library

Activities are grouped into colour-coded **chunks**, which helps you structure a class into short, varied segments:

| Chunk | Colour | Activities (suggested minutes) |
| --- | --- | --- |
| **Opening** | Grey | Welcome (5), Starter (10), Set-up (5), Recap (10) |
| **Input** | Blue | Mini-Lecture (15), Demo (10), Example (10) |
| **Practice** | Green | Guided practice (15), Independent task (20), Pair/group activity (20) |
| **Check** | Amber | Check for understanding (5), Feedback & Discussion (10), Share (10) |
| **Break** | Rose | Break (10) |
| **Close** | Violet | Recap (5), Summary (10), Next steps (5), Directed Learning (5) |
| **Other** | Light grey | Custom activity (10), Guest speaker (30) |

Activities don't come with resources. Choose them yourself from these built-in options: Figma, GitHub, GitHub Desktop, Graph paper, Miro, Mobile phone, Notes, OBS Studio, Pen & Paper, Quiz, Slides, Sticky notes, UX Lab, UX Lab computer, UX Lab webcams, VLE. Use **Other…** for anything else.

---

## Tips for teaching with it

- **Chunk the lesson.** Alternate *Input* (blue) with *Practice* (green) and put a *Check* (amber) after each new idea. Avoid long blue stretches.
- **Keep input short.** Mini-lectures of 10–15 minutes followed by an activity hold attention better than one long talk.
- **Plan to the minute, then leave slack.** Aim for the budget bar to be green, but keep one flexible activity (such as Independent task) near the end that you can shorten if you're behind.
- **Watch the drift, not just the countdown.** If you're "5 min behind", trim a later activity rather than rushing the current one.
- **Write outcomes first.** Then check that every activity supports at least one of them.
- **Reuse plans.** A saved plan works as your own template. Save each class as a `.json` file, then open last year's file, change the week number and adjust.

---

## Customising the app

All configuration is in the `<script>` block of `index.html`:

| Constant | Controls |
| --- | --- |
| `ACTIVITIES` | Activity types: label, chunk, colour, default minutes and default task text |
| `RESOURCES` | Resources offered in the dropdown (sorted automatically) |
| `DURATIONS` | Duration options in minutes |
| `EXTEND_SECS` | How much time **+5 min** adds |

The class length options (`#sessionLength`) and the warning times (`#optWarn`) are set in the HTML markup above the script.

---

## Project files

| Path | What it is |
| --- | --- |
| `index.html` | The app. Everything it needs is in this one file. |
| `tutorial.html` | The video tutorial and step-by-step guide. |
| `tutorial/lesson-plan-builder-promo.mp4` | The narrated walkthrough video, with captions burned in. |
| `tutorial/lesson-plan-builder-promo.srt` | Captions as a separate file, for uploading the video to YouTube, Panopto or a VLE. |
| `tutorial/poster.jpg`, `tutorial/img/` | The video's poster image and the guide's screenshots. |

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The page looks unstyled | Check your internet connection. Tailwind loads from a CDN. |
| No chime | Click anywhere on the page first (browsers block sound until you interact), make sure **Chime** is ticked, and check the system volume. |
| Notifications don't appear | Allow notifications for the site in the browser's settings and check your OS "Do Not Disturb" or Focus mode. |
| "That file does not look like a saved lesson plan" | Only `.json` files created with **Save plan** can be opened. |
| My plan disappeared | It's stored in the browser you used. In a different browser or on another computer the app starts empty. Open it in the same browser as before, or load your saved `.json` with **Open plan**. |

---

## Licence

[MIT](LICENSE) © 2026 Martin Reid. You are welcome to use, adapt and share it, as long as the copyright and licence notice stay with it.
