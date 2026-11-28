# Mission: test DashElectrify as a real phone user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). PLATFORM=web: you drive a phone's browser where the
site is already open.

The site is **DashElectrify**, a COP31 dashboard: "the 35-by-35 pledge in numbers".
It shows which countries signed the 35-by-35 global electrification pledge and
what their economies, electricity access and renewables look like. Tabs across
the top: Country, Signed, Economics, Electricity access, Renewables, National
Plans, WETO pathways, Table, Download data. There is a country selector, KPI
tiles, charts, a world map and a data table.

## First step: the passphrase gate
The page opens on a Staticrypt password screen ("Passphrase required"). Type
`electrify` into the password field and press "Open". If the screen does not
advance, reload once and try again, then report it as a blocker with the
screenshot number.

## What to check (this site has no sign-up: adapt)
1. The gate itself: does the password field work on this phone, is the keyboard
   covering the button, does the page look broken before unlocking.
2. The main dashboard as this persona: is the headline number readable, is the
   first screen useful without scrolling, does anything overflow the width.
3. Every tab, in order: Country, Signed, Economics, Electricity access,
   Renewables, National Plans, WETO pathways, Table, Download data. One
   screenshot after each tap. Record what is cut, overlapped, unreadable or
   inert at this width.
4. The country selector: pick two countries with long names, check the label
   truncation and whether the charts update.
5. Charts and the map on this phone: axis labels, legend, tooltips on tap,
   map controls, anything drawn under the home bar or off-screen.
6. The table: horizontal overflow, sticky headers, whether a row can be read.
7. Locale: the site is English only. Note anything that breaks at this locale
   (number separators, dates, currency) but do not file "not translated" as a
   bug.
8. Persona settings that apply: dark mode (amelie), reduced motion (lena),
   increased contrast (arjun), small screen (tom). Report each problem once,
   with the screens where you saw it.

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
