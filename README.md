# Peptide Calculator & Planner

A small, offline-capable web app for peptide reconstitution and dose math, a dose/titration planner, a daily log and a supplies inventory.

**Math tool only, not medical advice.** It never suggests doses or protocols: every number comes from what you enter. Check your own calculations and follow the advice of your prescriber or pharmacist.

## What it does
- **Calculator:** vial size, bacteriostatic water and dose give concentration and syringe units to draw, with a syringe diagram. Supports blends. Presets (BPC-157, TB-500, Ipamorelin, CJC-1295, Semaglutide, Tirzepatide, Retatrutide, …) fill in common vial sizes only.
- **Planner:** protocols with dose steps (titrate dose and/or frequency per step) and a calendar.
- **Today:** log doses, skips and undo.
- **Flexible dose times (optional):** Planner → Shifts & day types lets you define shift/day types (e.g. Day shift, Night shift, Day off) and say which applies each day (pick it on Today, a weekly pattern, or a repeating rotation such as 4 Day · 4 Off · 4 Night · 4 Off). In a protocol, tick “Vary times by day / shift” to give each shift (and/or each weekday) its own dose times. Only the clock times change: doses, frequency, logs and vial run-out stay the same. On Today, a one-tap pill switches the day's shift and the dose times update straight away; reminders and the calendar export follow the same times.
- **Inventory:** vials, BAC water, syringe types (injection and reconstitution/mixing, including your own custom types with gauge, needle length and pack size), swabs, with projected run-out and reorder warnings. Logging a dose uses one injection syringe; Reconstitute… uses one mixing syringe (both undoable).
- **Notifications (optional):** Settings → Notifications switches on dose reminders and reorder alerts (off by default; your browser asks permission only then). There is also a calendar export (.ics with alarms for every planned dose). Browser notifications only fire while the app is open or recently used, so use the calendar export for reminders that must always arrive.

## Privacy
Everything stays in your browser (localStorage). There is no server, no account and no tracking. Use Settings → Export/Import to back up or move data between devices. Data is per device and per URL.

## Install
Open the site on your phone, then use "Add to Home Screen" (iOS Safari: Share → Add to Home Screen; Android Chrome: menu → Install app). After the first visit it works offline.

## Files
`index.html` (the whole app), `manifest.webmanifest`, `sw.js` (offline cache; bump `CACHE_VERSION` when you change files), and icons.
