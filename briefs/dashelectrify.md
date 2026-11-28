# Mission: test DashElectrify as a real phone user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). PLATFORM=web: you drive a phone's browser where the
site is already open.

The site is **DashElectrify**, a COP31 dashboard: "the 35-by-35 pledge in numbers".
It shows which countries signed the 35-by-35 global electrification pledge and
what their economies, electricity access and renewables look like. The layout is
new: the tab row sits at the top of the page and stays there while you scroll.
Tabs: Table, Country, Economics, Electricity access, Renewables, WETO pathways,
National Plans. Table is the default view and carries the KPI tiles, the world map
and the country table. The download button is the round blue icon at the right of
the tab row.

## First step: the passphrase gate
The page opens on a passphrase screen ("Passphrase required"). Type `electrify`
and press Enter or "Open". If it does not advance, reload once and try again,
then report it as a blocker with the screenshot number.

## What to check
1. The gate itself: does the field work on this phone, is the keyboard covering
   the button, does the page look broken before unlocking.
2. The first screen after unlocking: is the tab row visible without scrolling, is
   the headline number readable, does the page fit the width.
3. Every tab, one screenshot after each tap. Record anything cut, overlapped,
   unreadable or inert at this width. Check that the tab row stays put while you
   scroll and that no tab label is sliced.
4. The country table: can you read the first columns, can you reach the last one
   (swipe sideways), does the header row stay above the data when you scroll down,
   is the country name column still labelled.
5. The world map: does it fill its card or sit in a letterbox, do the filter
   buttons work, is the legend readable and outside the map.
6. The download icon: does it produce a file or a visible confirmation.
7. Theme: the page should match the phone (dark phone, dark page). Report a
   mismatch with the screenshot.
8. Locale: the site is English only. Note anything that breaks at this locale
   (number separators, currency) but do not file "not translated" as a bug.

## Rules
- Take a screenshot after EVERY action and look at it before the next one.
  Number them in order.
- Budget: about 30 actions, then write the report. Stop earlier only if the page
  fails to load twice, or after 4 attempts on the same blocked step.
- A blocked step is a finding, not the end of the test.
- Write everything under `results/<persona>/`. Nothing else.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to
     reproduce, actual result, expected result, severity (blocker / major /
     minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they use this dashboard?
     score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Economics tab", "screens": ["05", "06"]}]}`
