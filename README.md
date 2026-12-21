# Work-Day-Scheduler

A simple calendar application that lets you save events for each hour of the work day (9 AM–7 PM), right in the browser.

The current version is a single self-contained `index.html` — inline CSS and JavaScript, no libraries or external assets — so it loads fast, works offline once loaded, and can be added to a phone home screen. (The original `script.js` and `style.css` are kept in the repo for reference but are no longer used.)

## Features

- Current date and time in the header, updated every minute
- Hour blocks for 9 AM–7 PM, color-coded past / present / future, with a "now" line that moves through the current hour
- **Autosave** as you type — no save button to forget
- Entries are stored per day in `localStorage` (keys like `scheduler:2026-12-21:hour-9`), so a new day starts fresh and yesterday's plan is not overwritten. Entries saved by the original version under undated keys like `hour-9` are picked up and migrated automatically.
- Planning progress bar showing how many of the 11 hours are filled
- "Jump to now" and "Clear day" (with confirmation) buttons
- Accessible: labeled fields, keyboard focus states, screen-reader announcements when entries save, dark-mode support, and respect for reduced-motion settings

## User Story

AS AN employee with a busy schedule
I WANT to add important events to a daily planner
SO THAT I can manage my time effectively

## Acceptance Criteria

GIVEN I am using a daily planner to create a schedule
WHEN I open the planner
THEN the current day is displayed at the top of the calendar
WHEN I scroll down
THEN I am presented with timeblocks for standard business hours
WHEN I view the timeblocks for that day
THEN each timeblock is color coded to indicate whether it is in the past, present, or future
WHEN I click into a timeblock
THEN I can enter an event
WHEN I type in that timeblock
THEN the text for that event is saved in local storage automatically
WHEN I refresh the page
THEN the saved events persist

## Deployment

https://letmego1st.github.io/Work-Day-Scheduler/

https://github.com/Letmego1st/Work-Day-Scheduler
