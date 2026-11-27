---
title: PacePPT user guide
---

## User guide

[Privacy policy](privacy.html)

**PacePPT keeps your PowerPoint talk on time, and your audience never sees it.**

PacePPT is a small, see-through window that floats on top of your full-screen slideshow. It tells you which slide you are on, how long you have spent on it, how much time it should take, and whether you are ahead of or behind schedule. When you share your screen in Zoom or Teams, PacePPT is left out of the picture: you see it, the people watching do not.

PacePPT never touches your slides. It only watches PowerPoint, so your clicker and arrow keys keep working exactly as before.

> Version 1.0 beta, published by Chris at Achieve Providers.

---

## What you need

- Windows 10 (version 2004 or later) or Windows 11. Earlier versions cannot hide the overlay from screen sharing; PacePPT warns you on the overlay if that happens (see "Hidden from screen sharing").
- Microsoft PowerPoint for Windows (the desktop app).
- You present by sharing your screen in a meeting app such as Zoom or Teams, with or without PowerPoint's Presenter View.

## Getting PacePPT

PacePPT is coming to the Microsoft Store. It is not there yet; this section will be completed when the beta opens.

## Quick start

1. Open your deck in PowerPoint.
2. Start PacePPT. A small dark window appears in the top-right corner of your screen.
3. Click **Plan** on the overlay. The Plan window opens and loads the slides from the deck that is open in PowerPoint.
4. Type your total time (for example `20` for 20 minutes) or pick **Finish at** and type a clock time.
5. Click **Use this plan**.
6. Start your slideshow. PacePPT starts timing the moment the show begins.

---

## The overlay

During a talk the overlay looks like this, from top to bottom:

| Line | What it shows |
|---|---|
| Top | The current time, with seconds. On the right: the **Plan** button and the **✕** button (closes PacePPT). |
| Slide row | **Slide 4 / 12**: where you are, and how many slides you will show. On the right: **Ends 3:45 PM**, the time your talk is due to finish. |
| Slide time | **1:12 / 2:00**: time spent on this slide, and the time it has. Under it a thin bar fills as the slide's time is used. On the right it says "this slide", or "this slide (plan 2:00)" when PacePPT has adjusted the time (see "How the time is shared"). |
| Schedule | **On pace**, **0:53 behind** or **1:10 ahead**. On the right: **17:05 left** (or **0:20 past end**). Under it a wider bar shows how much of the whole talk has passed, with a thin white tick marking where your plan says you should be by now. |
| Bottom | Messages, such as a plan reminder, an alert, or a confirmation after you press a hotkey. |

Hidden slides in your deck are skipped and are not counted in "Slide 4 / 12".

### Colours

The numbers and bars change colour so you can read them at a glance.

**This slide**

- Green: you have used less than 75% of the slide's time.
- Yellow: 75% to 100%.
- Red: over time.

**Schedule**

- Green: on pace, or ahead.
- Yellow: behind by at least 10 seconds or 3% of the whole talk, whichever is larger. In a 20-minute talk that is 0:36.
- Red: behind by at least 20 seconds or 8% of the whole talk, whichever is larger. In a 20-minute talk that is 1:36.
- "On pace" means within 5 seconds of the plan.

### Moving, resizing and fading the overlay

- **Move it** by dragging it anywhere on its dark background. Dragging never takes the keyboard focus away from your slideshow.
- **It stays exactly where you put it.** You can park it mostly off the screen to uncover something on a slide. PacePPT always leaves a small strip showing so you can find it and grab it again. It never jumps back by itself.
- **Make it bigger or smaller, or more or less see-through,** with the two sliders in the Plan window (section 4). Size goes from 80% to 150% (100% is normal). Opacity goes from 40% to 100% (75% is normal) and only fades the dark background; the text and bars stay solid. **Defaults** puts both back. The overlay changes while you move the slider.
- PacePPT remembers the position, size and opacity for next time.

---

## The Plan window

Click **Plan** on the overlay to open it. It opens on the same screen as the overlay, in front of your slideshow, and always fits on the screen. If your screen is small, the sections scroll while the **Use this plan** and **Cancel** buttons stay in view.

**1. Slides**

- **Load slides from PowerPoint** reads the deck that is open in PowerPoint: its name, its slide titles, and which slides are hidden. When you have no plan yet, it loads by itself as soon as the window opens.
- If you have no deck, type a **number of slides** (1 to 500) to plan without one.

**2. Time**

- **Total time**: how long the talk is. Type minutes (`20`), minutes and seconds (`7:30`) or hours (`1:05:00`).
- **Finish at**: a clock time (`14:30` or `2:30 PM`, depending on your Windows regional settings). PacePPT works out the time you have from the moment the slideshow starts.
- A line underneath tells you what that means, for example "If you start now (2:05 PM) you finish at 2:25 PM."

**3. Time per slide**

- Every slide starts with an equal share of the total time.
- **Type a time** next to a slide to give it exactly that long (for example `3` or `1:30`). That slide becomes **pinned**, and the other slides share what is left equally. Untick **Pinned** to hand the slide back.
- **Reset to equal split** unpins everything.
- A summary shows how much of the total your slides add up to.

**4. Overlay appearance**: the opacity and size sliders described above.

**5. Hotkeys**: reminds you of the two hotkeys, and says plainly if one of them is unavailable.

### PacePPT never changes what you typed

If your plan cannot work, PacePPT tells you in red and keeps your numbers exactly as you typed them. **Use this plan** stays greyed out until the plan fits. For example:

- *This plan does not fit.* Your pinned slides add up to more than the total. PacePPT shows which slides to change, and says to shorten one, unpin it, or raise the total time.
- *Not enough time.* The pinned slides leave less than 5 seconds for each of the others.
- An amber note appears if every slide is pinned and they add up to less than the total. PacePPT then spreads the spare time across the slides in proportion during the talk.

### Plans are remembered

When you click **Use this plan**, PacePPT remembers it for that deck. The next time you load the same deck, the plan comes back with the same total length and your pinned slides. (If you used **Finish at**, the length comes back as a time from now, not as the old clock time.) You still have to click **Use this plan** again; PacePPT never applies an old plan on its own.

- A saved plan is only reused if the deck still has the same slides in the same order. If you have added, removed or reordered slides, PacePPT says so and starts a fresh plan. Slides are recognised by PowerPoint's own slide ids, so editing a slide's text does not matter.
- PacePPT remembers your 100 most recent decks.
- A deck that has never been saved to a file (like "Presentation1") cannot be remembered. PacePPT tells you so when you click **Use this plan**; the plan still works for this talk.

---

## During your talk

### PacePPT follows your slides

PacePPT reads which slide you are on about four times a second. Go forward, go back, jump to a slide: PacePPT follows. It also copes when PowerPoint is busy (for example when a dialog is open) by keeping the last reading and trying again.

If you start the show from a slide other than the first, the time is shared between that slide and the ones after it.

### How the time is shared

The target end time is fixed when the show starts: the moment you start plus your total time, or the clock time you chose.

Each time you arrive at a slide, PacePPT works out how much time that slide gets:

> time left until the end, shared among this slide and all the slides after it, in the proportions of your plan.

The time stays fixed while you are on that slide, and the slide timer starts again from 0:00.

For example, in a 20-minute talk with 10 equal slides (2:00 each), you spend 3:00 on slide 1. When you reach slide 2 there are 17:00 left for 9 slides, so each now gets 1:53, and the overlay shows "this slide (plan 2:00)" to remind you what the plan said. Because every slide you finish early gives time back to the rest, you are always shown a realistic time, not an impossible one.

The schedule line compares you with the original plan. After that 3:00 slide it says **1:00 behind**; as you follow the shorter times it shrinks.

### If time runs out

PacePPT is honest about it. When the end time passes, the overlay says, for example, *Out of time: 1:20 past the end time, with 3 more slides to go.*, the time left turns into "past end", and every slide you move on to shows 0:00 in red. Before that, when less than 5 seconds per slide is left, it warns *Almost out of time*. PacePPT does not invent extra time.

### When the slideshow ends

The final numbers stay on the overlay: **Finished (12 / 12)** with **Finished on time**, **Finished 0:40 over** or **Finished 1:05 early**. They stay until you start another show, apply a new plan, or press the reset hotkey.

### Waiting for a show

Before the slideshow starts, the overlay tells you what it sees:

- *Looking for PowerPoint...*
- *PowerPoint is not running*
- *PowerPoint is open. Start the slideshow.*

and always whether a plan is ready: *No plan yet. Click Plan to set one.* or the name and length of the plan in use. Once the show is running without a plan, it shows the slide number and the same "No plan yet" reminder.

If you click **Use this plan** while a show is running, the clock starts again from the slide you are on.

### Safety checks

PacePPT will not time a talk against the wrong plan. It stops and says why if:

- the plan was made for a different deck (*The plan was made for "Q3.pptx" but the slideshow is "Q4.pptx"*);
- the show has a different number of slides than the plan;
- the plan does not fit its total time.

Open **Plan** and load the deck again to fix any of these.

---

## Using Presenter View

PacePPT works the same with or without PowerPoint's Presenter View, because it follows the slideshow itself. Your clicker, the arrow keys, and Presenter View's own buttons all move PacePPT along.

- **Put the overlay on the screen where you look at Presenter View.** Drag it there once; PacePPT remembers the spot. It floats above Presenter View and never takes the keyboard away from it.
- **Keep it clear of what you need.** Presenter View shows your notes, the next slide and its own timer. Drag the overlay to a corner that covers none of them. Presenter View's timer only counts how long you have been presenting; PacePPT's numbers measure you against your plan, so the two are separate.
- **The audience sees neither.** PacePPT is hidden from screen sharing whichever screen you share, and the Plan window and the hotkeys work with Presenter View in front.
- **Closing the Plan window hands the keyboard straight back to PowerPoint,** so your clicker keeps working.
- PacePPT was tested with Presenter View on two screens (slideshow on one, Presenter View on the other). Presenter View on a single screen has not been tested.

---

## Hotkeys

Both work from anywhere, even with the slideshow full screen, and never take the keyboard focus from PowerPoint.

| Hotkey | What it does |
|---|---|
| **Ctrl + Shift + Alt + R** | **Reset the clock.** Starts the timing again from the slide you are on, for example when you started the show early. It is not a pause: counting restarts from now. With *Total time*, the full time starts again from now. With *Finish at*, the finish time stays and the slide times are re-fitted to what is left. After a show has ended, it clears the final numbers. |
| **Ctrl + Shift + Alt + I** | **Hide or show the overlay.** PacePPT keeps timing while it is hidden. The overlay is always shown when PacePPT starts. |

A short confirmation appears on the overlay for 3 seconds (*Clock restarted at slide 5*, *Overlay shown*, and so on).

The hotkeys are fixed on purpose, so they are the same for everyone. If another program on your computer already uses one of them, PacePPT tells you on the overlay when it starts, and the Plan window lists it as **NOT AVAILABLE**.

---

## The tray icon

PacePPT puts a small icon (a dark disc with a green arc) in the Windows notification area, next to the clock. It is always there, so you can bring back a hidden overlay or quit PacePPT without remembering a hotkey.

- **Left-click** the icon to hide or show the overlay, the same as the hotkey.
- **Right-click** it for the menu: **Hide overlay** or **Show overlay** (with its hotkey shown beside it), **About PacePPT**, and **Quit PacePPT**. Quitting works even while the overlay is hidden.
- **About PacePPT** shows the version, how to send feedback, and a button that opens the folder with the log file.
- On Windows 11 a new icon starts in the hidden-icons box (the **^** button). Drag it onto the taskbar if you want it always visible.
- The menu is kept out of screen sharing like every other PacePPT window. The icon itself and its hover text are drawn by the Windows taskbar, so PacePPT cannot hide those. The audience only sees them if you share a screen that shows the taskbar, which a full-screen slideshow does not.

---

## Hidden from screen sharing

PacePPT asks Windows to leave all of its windows out of any screen capture, so Zoom, Teams and similar apps do not include them when you share your screen. That covers the overlay, the **Plan** and **About** windows, any error message, and the small tooltips and right-click menus they open. So you can open **Plan** in the middle of a talk and the audience still sees only your slides. This is checked every time a PacePPT window opens. If Windows ever refuses (for example on a version that is too old), the overlay and the Plan window show a red warning, **Not hidden from screen sharing! The audience may see this window.**, so you are never unaware.

This protects you from screen **capture** only. A projector or second screen that your audience can physically see shows whatever is on that screen, including PacePPT.

---

## Screens and scaling

PacePPT works with one screen or several, at any scaling.

- **Laptop only, external monitor only, duplicated screens, extended screens**: all work.
- **Different scaling on different monitors** (for example 150% on a laptop and 100% on an external monitor): the overlay is redrawn sharply as you drag it from one to the other, and stays under your pointer.
- **PacePPT remembers which monitor** the overlay was on, and where. If that monitor is not connected (a laptop undocked, or you are on the second screen only), the overlay appears at the same place on the screen you have, and PacePPT still remembers the original monitor for next time.
- **If a monitor is unplugged while the overlay is on it,** the overlay moves into view on the screen that is left.
- The Plan window opens on the monitor where the overlay is.

---

## Good to know

- **One PacePPT at a time.** Starting PacePPT again does not open a second one; it brings the running one back, even if it is hidden, and says *PacePPT is already running*.
- **To quit PacePPT,** click the **✕** on the overlay, or choose **Quit PacePPT** from PacePPT's icon in the notification area (see "The tray icon"). The second way works even when the overlay is hidden.
- **PowerPoint and PacePPT must run at the same privilege level.** If PowerPoint was started as administrator and PacePPT was not (or the other way round), PacePPT cannot reach it and says so.
- **PacePPT only watches.** It never changes your slides, your deck, or PowerPoint's settings.

### What PacePPT does not do (yet)

- **Slide ranges and custom shows.** If PowerPoint is set to *Show slides: a slide range* or a *custom show*, the slide count would be wrong, so PacePPT says *PacePPT cannot pace a slide range or a custom show yet* and shows only the slide number. In PowerPoint use *Slide Show > Set Up Slide Show > Show slides: All*.
- **No pause.** The clock always follows real time. This is on purpose, so an interruption does not make you think you have more time than you do.
- **Slides that run inside the meeting app** (for example Teams' "PowerPoint Live") are not read: the slideshow has to run in desktop PowerPoint.
- **Other presentation programs** (Keynote, Google Slides, LibreOffice) are not supported. Neither is PowerPoint on Mac or on the web.
- **Hotkeys cannot be changed.**

---

## If something goes wrong

PacePPT tells you instead of just disappearing.

- **A one-off problem:** PacePPT keeps running and shows a red line on the overlay for a minute: *Something went wrong in PacePPT. It is still running.*
- **A serious or repeating problem:** a small window says **PacePPT has to close**. It does not take the keyboard, so your slideshow carries on and your clicker keeps working.
- **Either way,** the details are saved in the log file. To find it, right-click the tray icon, choose **About PacePPT**, and click **Open log folder**.

---

## Send feedback

E-mail **achievesoft@outlook.com**. The About window has buttons to copy the address or start an e-mail.

It helps to say:

- which parts of the overlay you use, and which distract you;
- what you expected and what happened instead;
- your Windows version, how many screens you used, and whether you used Presenter View.

If something went wrong, attach `PacePPT.log`.

---

## Your data

PacePPT does not use the internet and sends nothing anywhere. It keeps its files in its own data folder on your computer. To open that folder, right-click the tray icon, choose **About PacePPT**, and click **Open log folder**. Uninstalling PacePPT deletes the folder and everything in it. The files are:

| File | What is in it |
|---|---|
| `settings.json` | The overlay's position (which monitor, and where), its size, and its opacity. |
| `plans.json` | One saved plan per deck: the deck's name and file location, each slide's id, its time, whether it is pinned, and the total. No slide text is stored. |
| `PacePPT.log` | When PacePPT started and closed, your Windows version, and details of any problems. PacePPT never writes slide text to it, and removes your Windows user name and presentation file names. It stays small: when full, it is renamed `PacePPT.log.old` and a new one starts. It leaves your computer only if you send it. |

To make PacePPT forget everything, close it and delete these files. If `plans.json` ever becomes unreadable, PacePPT keeps a copy named `plans.json.bad` instead of overwriting it.

---

## Troubleshooting

| You see | What to do |
|---|---|
| *PowerPoint is running but PacePPT cannot reach it...* | Close one of them and start both the normal way (not as administrator). |
| *Cannot read PowerPoint* | A PowerPoint dialog may be open. Close it. PacePPT keeps trying. |
| *The plan was made for ... but the slideshow is ...* | Click **Plan**, load the right deck, and click **Use this plan**. |
| *The show has N slides but the plan has M* | The deck changed. Click **Plan**, click **Load slides from PowerPoint**, and click **Use this plan**. |
| A hotkey is listed as NOT AVAILABLE | Another program already uses that combination. Close that program, or avoid it. |
| The overlay is gone | It may be hidden: press **Ctrl + Shift + Alt + I**, click PacePPT's icon in the notification area, or start PacePPT again. |
| *The finish time has already passed.* | The clock time you chose is earlier than now. Choose a later one, or use **Total time**. |

---

## Independence and trademarks

PacePPT is an independent program. It is not made by, affiliated with, sponsored by, or endorsed by Microsoft. "PPT" in the name is only the common short name for PowerPoint presentations; PacePPT works alongside Microsoft PowerPoint and does not include any Microsoft software.

Microsoft and PowerPoint are trademarks of the Microsoft group of companies. Zoom, Teams and other product names mentioned here belong to their respective owners.