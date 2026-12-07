# WB Crew Duty Check

A single-page tool that reads West Midlands Bus “WB CREW DUTY SUMMARY” PDF files and checks every duty against the crew duty rules.

PDFs are read in your browser with [pdf.js](https://mozilla.github.io/pdf.js/). Nothing is uploaded anywhere.

## Your data and backups

Everything stays on your computer, in the browser you use RET in. Jobs and rota jobs are kept in the browser's database (IndexedDB), which holds far more than before (a rota job with its duty files is about 0.7 MB); garages and small settings are kept as before. Data saved by an older version moves there by itself the first time the new version opens.

**☰ → Save backup…** saves everything in RET – jobs, rota jobs, garages, drivers and settings – in one `.json` file (e.g. `RET backup 26-11-2026.json`). **☰ → Load backup…** puts it all back; it replaces what is in RET now, so it asks first. Use it to keep a copy, to move RET to another computer, or between the web page, the installed app and the Chrome extension (each keeps its own data).

## Install as an app

RET can be installed from the GitHub Pages address as a desktop app (Chrome or Edge, no administrator rights needed): open the page, then **☰ → Install RET as an app** (or the install icon at the right of the address bar). RET then has its own window, a Start menu and taskbar icon, and works without internet after the first visit. Jobs and settings are the same as on the web page (same browser storage).

**Saving files**: on the GitHub page, in the installed app and in the Chrome extension every Save button opens the Windows **Save as** window, so the file can go straight to any folder or network drive (e.g. N:\OmniHub\L44H). It remembers the last folder separately for each kind of file (.RIF, .DIF, .ORD, .csv, .json). Cancel saves nothing. Where the browser does not offer this window, the file is downloaded to the Downloads folder as before.

The installed app opens OmniROTA files from Windows: right-click an `.ORD`, `.DCL`, `.ORL`, `.RIF` or `.DIF` file → **Open with → RET** (select the `.ORD` with its `.DCL` files together to open a rota with its duties). The first time, Windows or Chrome asks to allow RET to open these files. Updates uploaded to GitHub reach the app the next time it opens online.

## How to use

The page opens in the **Rota Editor Tool**. **Duty check** and **Driver assignment** are in the **☰** menu in the top left corner; the menu button shows the view you are in.

1. Open the page (see GitHub Pages below) and choose **☰ → Duty check**.
2. Click **New job: choose PDFs** and select one or more duty summary PDFs (for example Mon–Thu, Friday, Saturday and Sunday together).
3. Each upload creates a new **job**. Earlier jobs stay in the **Jobs** list, so you can go back to previous analyses. Click a job name to rename it.
4. **Add PDFs to this job** adds files to the selected job. A file with the same name replaces the old one.
   You can also choose the `.DCL` duty files (e.g. `WBMHH55.DCL`, `WBFOH55.DCL`, `WBSAH55.DCL`, `WBSUH55.DCL`) instead of PDFs: every piece is read with sign-on, board, times and sign-off, and compass, relief, time on bus and pay are worked out exactly as in the duty summary PDF. Where a duty has two versions, the school holidays version (1) is left out.
5. Use **Errors only / All**, the type filter and the search box to look through duties. **Download errors (CSV)** saves the errors of the selected job for Excel.

## Garages

Use **Garage** (top right, next to Undo) to switch between depots, e.g. West Bromwich and Walsall. **Garages…** adds, renames or deletes a garage. Each garage keeps its own:

- duty rules and 4 Day duty numbers,
- driver assignment settings, including its rotas and their duty numbers,
- driver list,
- sub rota duty numbers in the Rota Editor Tool.

Jobs and rota jobs are listed under the garage they were made in. A new garage can start from the default rules or copy the rules and settings of another garage (without its rotas, drivers or 4 Day numbers). Everything made before garages existed belongs to West Bromwich.

**Sharing garage settings:** in Garages… → **Save garage settings** downloads a `.json` file with the selected garage’s duty rules, 4 Day numbers, driver assignment settings and sub rota numbers. Drivers, jobs and rota jobs are not included. Another user opens Garages… → **Load garage settings** and chooses the file: it is added as a new garage (named after the file; if the name exists, a number is added, e.g. “Walsall (2)”) and becomes the selected garage. Their drivers are added separately.

## Schedule cost

**Rota statistics** and **Global statistics** end with **Schedule cost**: lines, minimum, hours worked, make up, excess over the minimum, excess paid × 1.25 and paid hours (h:mm and decimal), per sub rota and in total for the rota job. Minimum rule: every line is paid at least the sub rota's minimum week value (35:30, 37:30 for 4 day and SCH), and every hour over the minimum × the excess rate. As worked (PTS, SUOT, OLPT by default): the hours on the lines, no minimum, no enhanced rate. The rule is in Sub rota settings (Pay), the rate in Main rota settings (Excess hours paid ×, default 1.25). Example S22: 6 × 35:30 + 1:22 × 1.25 = 214:43.

## Rotas and duty numbers

**Rotas and duty numbers** (Duty check) is one list per garage: rota name, the sub rota it belongs to in a rota file (**Sub rota**, empty = the same name), routes, duty numbers for Mon–Thu, Fri, Sat and Sun, and **4 day**. Driver assignment shows the same rotas, and the Rota Editor Tool takes each sub rota's **Duty numbers of this rota** from it; numbers changed in Sub rota settings go back into the list. When ranges overlap, the narrowest range wins (790-799 is Soho 4 day, not Soho 701-799). Under the table: how many duties of the open job each rota gets, and the duties on no rota.

## Duties total

**Duties total** (Duty check header) is the WB duties total sheet for the open job: per rota MF (Mon–Thu or Mon–Fri PDF), SAT, SUN, **Sunday on rota**, **Total rota lines** = (MF × 5 + Sat + Sunday on rota) ÷ 5 (÷ 4 for a 4 day rota) and **Total rota lines with spare**, with Total 5 day, Total 4 day and Total. Sunday on rota (Sunday duties on the lines) and lines with spare (lines) come from the chosen rota job for rotas linked to a sub rota; otherwise write them in, as for "any work" rotas without duty numbers (MF, Sat, Sun written in). **OT pieces** are straight duties (one piece) with duty time under 3:00 (changeable in the report): they are not counted in MF, SAT, SUN or the rota lines, show as `+3 OT` next to their rota and have their own row under Total. Write `ANY` in a rota's duty numbers for a rota without duties of its own (Special, Part time). Two rotas may share numbers (S22 works Oldbury Sunday duties): the duty is counted once, for the rota higher in the list. Staff bus duties are listed under the table. **Copy table** for Excel / Sheets, **Save CSV**.

## Bus / crew hours

**Bus / crew hours** (Duty check header) totals the PDFs of the open job, one row per PDF: duties, bus hours (Time On Bus total), staff bus, duty time, paid time, each also less staff bus. Paid time is the Pay Time column on Sunday and the duty time on other days. The last row is the week total: each PDF × the days it covers (Monday to Thursday ×4, Monday to Friday ×5, other days ×1).

Staff bus is every piece on a board starting with one of the **staff board prefixes** (default `SB/, STA/F, STF/`; saved with the rules): SB/41 and SB/43 on West Bromwich Saturdays, STA/F1–F3 every day at Walsall. A duty with only staff pieces is taken off whole. In a duty that also has service pieces, the staff part is the duty time less the service pieces (book on + time on bus + book off), so the paid break goes with the staff part. Example: 574 is 6:33 − 3:56 = 2:37.

**Week by day** gives Sun to Sat in decimal hours (h:mm ÷ 60, 2 decimals), less staff bus: Bus Hours, Allowances (duty − bus), Total Duty Time and Total Paid Time, with the total as the sum of the days. **Copy days for tracker** copies the 7 × 4 numbers: click the Sunday Bus Hours cell in the Bus and Crew Hours Tracker and paste. **Copy table** copies the PDF table for Excel; **Save CSV** saves it.

## 4 Day duties

The **4 Day duties** panel in Duty check holds the 4 Day duty numbers of the selected garage, separately for Mon–Thu, Friday, Saturday and Sunday PDFs. Write numbers or ranges, comma-separated: `2401-2499, 2510`. Keep the letter for lettered duties: `F2401-F2499`. Under each field you see how many duties of the selected job match. The numbers are used by Duty check, Driver assignment and the Rota Editor Tool (Sunday 4 Day premium, applied when a rota is opened).

Jobs, rules and manual type changes are saved in the browser you use (local storage). They are not shared between computers or browsers, and clearing your browser data removes them.

## Driver assignment

Open the **Driver assignment** tab to give duties to drivers. **Duties from job** (Assignment section) chooses which Duty check job is used; by default it is the job open in Duty check.

1. Add drivers, or copy the rows from your Google Sheet (columns No to saturday) and use **Paste from Google Sheets**. `RD` in a day column becomes a rest day.
2. For each driver set **Rota** (WB, Soho, Bearwood, Oldbury), **Duty type** (Early, Late, Finish before, Start after, or both), **Special condition** (minimum break or specific routes) and working days.
3. The tool picks a duty for each working day so each driver's weekly pay is as close as possible to the target (default 35:30). Duties can differ from day to day, and duties with duty-check errors can be used (both can be changed in the settings). Drivers with a lower No are served first.
4. Click a duty to change it by hand. Your choice is marked **fixed** and the other drivers are re-planned around it.
5. **Export to rota** sends the result to the Rota Editor Tool: choose a rota job and a sub rota (or a new one). Each driver becomes a line with the driver's name under the line number.
6. **Export to Google Sheets**: one row per driver with number, roll number, name, rota, the requests (duty type, special condition, working days, notes — optional) and the duty given on each day (RD on rest days), plus weekly pay, difference to the target and the reason for any day without a duty. Optionally each duty shows sign-on, sign-off and pay. *Copy table* and paste into cell A1, or *Download CSV* and use File → Import in Google Sheets. Duty numbers keep their leading zeros (012).

Rotas and their duty numbers are set under **Assignment settings**: rename a rota by editing its name, **Add rota** for a new one, × to remove one. West Bromwich defaults:

| Rota | Mon–Thu | Fri | Sat | Sun |
|---|---|---|---|---|
| WB | 001–099 | F001–F099 | 401–499 | 821–899 |
| Soho | 201–399 | F201–F399 | 501–599 | 701–799 |
| Bearwood | 3001–3099 | F3001–F3099 | 6001–6099 | 7601–7699 |
| Oldbury | 7001–7199 | same as Mon–Thu | 7501–7599 | 9501–9599 |

Oldbury runs the Mon–Thu duties on Friday too, so Oldbury Fridays are planned from the Mon–Thu PDF.

Every driver gets at least 11:00 rest between finishing one duty and starting the next day's duty (editable). With **Finish before**, duties that finish closest to the requested time are preferred.

Early means book off by 14:30 and Late means book on from 15:00 (both editable). Routes come from the running board numbers: 12/xx covers routes 12 and 13, 87/xx covers 82 and 87, and any other board runs its own number (74/10 is route 74). A specific route request means every piece of the duty runs on one of the requested routes. Jobs uploaded before this version have no sign-on/off times stored, so upload their PDFs again to use time and route requests.

## Rota Editor Tool

Works like OmniROTA. Export the rota (`.RIF`) and its duties (`.DIF`) from OmniROTA and open them in the **Rota Editor Tool** tab. The `.DIF` file gives the exact sign-on/off times, values and pay codes; without it the duties of the selected PDF job are used.

- **Layout**: one row above the rota. **File** holds Open OmniROTA folder, Open rota file, Load duties, Remove duty file, Save for OmniROTA and Save Rota/Duties file for DAS, with the name of the open rota file and where the duty times come from. Next to it: Current rota, Sub rota settings, New sub rota, Main rota settings and the summary of the sub rota (lines, week, under, over, problems). Messages show for a few seconds over the rota (errors stay until clicked); **ⓘ** shows the last message again. **Rename** (or double-click the job) renames the rota job.
- **Balance weeks → Keep these days as they are**: tick days that must not change on any line (e.g. Thursday on Christmas Eve after Special days). Their duties, SP (still counted at the SP value, 7:06 or 9:23) and empty days stay where they are; the other days are balanced around them, keeping the 11:00 rest. Days with special duties are ticked for you (and Sunday + Monday in a BHM copy); the choice is remembered for the rota job.
- **Rota duty → Clear all…**: clears every duty and SP on the sub rota (tick **Including RD** to clear the rest days too); kept lines stay. Undo puts it back.
- **Rota duty → RD pattern…**: puts the rest days on every line of the sub rota, then clears the duties ready for Auto-fill (kept lines stay). Choose **rest days per week** (2, or 3 on a 4 Day rota), **most working days in a row** (7 is usual; counted across weeks as the rota moves), **weekend off** (Saturday and the next Sunday, at least once in every 2, 3 or 4 weeks, or no rule), **long weekends** (a Friday off before a weekend off and a Monday off after it: 4 days Fri–Mon, or 3 days Fri–Sun / Sat–Mon), **never two Sundays worked in a row** (ticked by itself when Sunday has rest days on at least half the lines) and **rest days together**. The pattern is made the way a scheduler does it by hand: Saturdays off first, spread evenly; then Sundays, so the weeks that work Sunday are spread evenly (e.g. 13 Sundays worked on 38 lines: every 3rd week, once every 2nd) and every Saturday off is followed by a Sunday off; then a Friday off with the Saturday off and a Monday off after the weekend; then the other weekdays, keeping the days in a row within the limit (a Thursday off the week before a Fri + Sat off). Week 1 always starts with a Sunday worked (when no line is kept). When the weeks are worked out, Saturday and Sunday get all the rest days they can, so the spare (SP) falls on Monday–Friday; with long weekends Friday, Monday and Thursday come next, then Tuesday and Wednesday. **Duties each day** (Sun–Sat) start from the duties with the sub rota's numbers that no other sub rota has (or the duties on it now) and can be changed for a new timetable; tick **Add spare drivers** (10 % by default) for extra drivers who get SP. **Work out the weeks** gives the number of lines (weeks) the sub rota needs – enough working days for every duty (and spare), no day short of drivers, and enough rest days on Saturday and Sunday for the weekend-off rule – says which of these decides it, fills in the rest days per day and offers to change the sub rota to that many lines (lines are added or taken off at the end; kept lines stay). **Rest days on each day** start from the rota as it is (or from the duties each day has) and can be changed: fewer rest days on a day means more drivers working it. The message after says what the pattern gives (days in a row, weekends off, long weekends) and what could not be met. The rules pull against each other: e.g. at most 7 days in a row with a weekend off in every 3 weeks leaves room for fewer long weekends than 8 days or no weekend rule.
- **File → Save Rota file for DAS** asks which sub rotas to save: all (the same file as before), only the current one, or any you tick.
- **File → Save Duties file for DAS** asks which duties to save: tick the days (each shows how many duties it has), then tick the duties; **Find** narrows the list (e.g. `700-799`, `2401`, `E*`), **Select all shown** / **Clear shown**, and **Only the current sub rota's duties**. With everything ticked the file is the same as before; otherwise only the chosen duties' D, L and V lines are written. A duty on more than one day is written once.
- **Check duties** (Tools, and by itself after a rota is opened or duties are loaded, when something needs fixing; like Check Duties in OmniROTA): lists every duty number on the rota that the duty files do not have for that day. For each one choose **Replace with** its special version when there is a free one (2005 on Christmas Eve → E2005), **Clear** (the day is left empty, to fill with Auto-fill, Special days or by hand) or **Keep**, then **Apply** (Undo puts everything back). It also lists, per day, the duties in the files that no line works.
- A rota with its own duty file (opened from an OmniROTA folder, or with a .DIF / .DCL loaded) takes its duties only from that file: a day the file has no duties for (e.g. Christmas Day, Boxing Day) has none, and no duties are taken from a PDF job in Duty check.
- **RD column** (next to Week): the number of rest days in each week. **Sub rota settings → Rest days per week** sets how many the sub rota should have: Automatic (what most lines have), a number (2, or 3 on a 4 Day rota), or **No rule** when every week can have a different number (e.g. PTS rotas: nothing is marked). A week with another number shows red and counts as a problem.
- **Week type and Keep** of a line: click the small tag under the line number (e.g. *Early*, or *Late 🔒* for a kept line) and choose the week type or tick **Keep**.

- **Add new OmniROTA** (next to the rota jobs) and **File → Open OmniROTA folder** read only the rota files (`.ORD`), duty files (`.DCL`) and `.ORL` files at the top of the chosen folder; subfolders and other files are not read. Chrome and Edge ask once to let the page view the folder; nothing is uploaded, the files are read in the browser. Other browsers use their folder picker instead. A new rota job is made for the rota.
- The folder is searched for the rota files (`.ORD`) and the duty files (`.DCL`). If there is more than one rota (e.g. the original and a `ROCR` copy) or more than one set of duty files, it asks which to open. The duty pieces come from the `.DCL` files, or from the rota's own `.ORL` file when there are none; they are used for the duty rule checks in Global statistics. Choose the OmniROTA folder with the rota's `.ORD` file (or open the `.ORD` with *Open rota file*). It holds everything: all sub rotas and lines, every duty with sign-on/off, value, type (E, M, L, S as set in OmniROTA), pay grade and days, plus each sub rota's minimum/maximum week, stand-by pay, minimum rest and Up/Static/Down, the start date and the RD/SP codes. No separate RIF or DIF export is needed. Where a duty has school-day and school-holiday versions, the version used by the rota lines is kept.
- **Sunday 4 Day pay**: OmniROTA stores only the duty value (time worked) for Sunday 4 Day duties in the `.ORD`. The duty files (`.DCL`, or the rota's `.ORL`) have the value as paid, with the 16% premium, and that value is used. Only without them is the pay value worked out as the duty value plus the 16% premium (× 1.16, editable in Main rota settings), marked `*` in the duty list. Which duties are 4 Day comes from the Sunday field of the 4 Day duties panel in Duty check (790-799 for West Bromwich). **Save for OmniROTA** writes the pay value into the duty table and the week totals; a file saved here (… ROCR) is not given the premium again when reopened.
- **Global statistics** (Tools) starts with checks, each ✓ or ✗ with the list behind it: all duties allocated (every duty in the duty list is on a rota line), no duty used twice, **RTA: 11:00 rest between days** on every line of every sub rota (also Saturday → next line's Sunday, whatever the sub rota's own setting), duty rules from the Duty check tab (compass, relief, time on bus — worked out from the duty pieces in the `.ORL` or `.DIF` file), all duty numbers known, and no empty days. Below it: one table with every sub rota of the job — lines, average week, short weeks, make up and the lowest make up possible, long weeks and excess hours, expected/worked/roster hours, RD, SP, incomplete weeks and lines with problems — with a total row. Click a sub rota to open it.
- **Lines on screen** (View): Normal, or 10, 15, 20, 25 or 30 weeks at once; cells get smaller (two rows, then one row) to fit. On a wide screen the Rota Editor Tool fills one screen, with the toolbar always visible.
- **Load duties (.DIF / .DCL)** also takes `.DCL` duty files. Each duty goes on the days in its days code (`$` Sunday, `M T W H` Monday–Thursday, `F` Friday, `S` Saturday, e.g. `MTWHF`), so special duties such as `E2001` on Christmas Eve only (`H`) or `X…` duties between Christmas and New Year go on their own days. Letters in duty numbers are ignored for the subsets: E2001 belongs to the same sub rota as 2001. On a rota from OmniROTA the new duties are added to the duty list of those days; Auto-fill puts them only into empty days.
- **Rota jobs**: opening a rota (.RIF) creates a new rota job, saved in the browser with its duties, week types and settings. **Copy job** duplicates the current one: rename it, then **Load duties (.DIF)** to try new duties on the same rota. **New job** starts empty; **Delete job** needs a second click.
- **Duty numbers of each sub rota** (Sub rota settings → *Duty numbers of this rota*): ranges for Mon–Thu, Fri, Sat and Sun, comma-separated. They drive the Subset filter, the list of duties on no rota, Auto-fill and Balance weeks. WB, SOHO, BW and OLD start with the defaults from Driver assignment.
- **Current rota** (top right) picks the sub rota. Each line shows duty number, type (E, M, L, S), sign on and off, and value; the yellow column is the week total, red with the difference when it is under the minimum or over the maximum week value.
- Click a cell, then click a duty in **Duties available for …** on the right to put it there. **All duties / Unassigned** and **Subset** filter the list; **Line** shows where a duty is already used.
- Rest under the minimum daily rest is highlighted on the sign-off and sign-on times, also from Saturday to the next line's Sunday when the rota moves up or down.
- Toolbar: Edit, Clear, Enter 'SP', Toggle 'RD', Insert and Remove lines, and:
  - **Swap days** opens *Rota line check and swap*: two lines side by side, click a day to select it, move the lower line with ▲ ▼ or Jump to, Switch weeks, Cross scrolling, and swap *duties on selected day*, *day and following days*, *duties all week* (RD and SP stay) or *complete weeks*.
  - **Auto-fill** puts duties that are on no rota into empty days (keeping the minimum rest, longest duties to the shortest weeks); if no empty day fits, the duty replaces an SP day, except in full SP weeks. If empty days are left with no duty, it asks whether to enter SP.
  - **Balance weeks** rearranges the rota's own duties for the lowest make up time: no week above the minimum while another is below it, no week over the maximum, minimum rest kept. The message shows make up before and after, and the lowest possible with the hours on the rota. Empty days stay empty. RD stays; weeks that are SP on every working day are never changed, other SP days can move. Option **West Brom Special**: where possible, an early-finish duty before rest days and a later-start duty after rest days.
  - **Special days** (Christmas Eve, the days between Christmas and New Year …): load the special duties first with *Load duties (.DIF / .DCL)*, then choose the days and the letter of the special duties (found automatically, e.g. E or X). On those days every duty on the rota changes to its special version: 2001 → E2001. If that one is missing, already used or breaks the minimum rest, the most similar free special duty of the same sub rota's subset is used (closest sign-on and sign-off); if none fits, SP. RD and SP stay, other days are not touched, each special duty is used once, and the message lists special duties not used. Works on all sub rotas or only the current one; Undo puts the normal duties back (or use Copy job first). Option **Change every duty to SP**: every duty (and empty day) on the chosen days becomes SP; tick *including RD* to turn rest days into SP too.
  - **BHM (Bank Holiday Monday)** makes a copy of the rota job in which Monday runs the Sunday duties; the normal rota job is not changed. In every sub rota the Monday duties come off; Monday RD and SP stay. A week with a Sunday duty works the same Sunday duty on Monday, or the most similar free one (closest sign-on) when the minimum rest to Tuesday does not allow it. **Walsall rule**: a week with Sunday RD gets SP on Monday. **West Bromwich rule**: the Sunday duties left over go to weeks with Sunday RD that work Tuesday (closest to their own Monday sign-on, first those of the same sub rota, then other Sunday duties within its subset, the Sunday duty numbers set in Sub rota settings: Soho duties on SOHO, Oldbury duties on OLD), and a week with Tuesday RD, or when the duties run out, gets SP. Each Sunday duty is used once. The message lists Sunday duties not worked on the Monday. The copy can be saved for OmniROTA like any rota. In the copy, Balance weeks never moves Sunday or Monday (duties and SP stay where BHM put them); it balances Tuesday to Saturday around them.
  - **Rota statistics**: total lines, shortest/longest/average week, short weeks and make up time, long weeks and excess hours, expected/worked/roster hours, rest, standby and incomplete weeks, plus a per-day count and the list of problems.
- **Week types**: under each line number choose Any, Mix, Early, Midday, L/M or Late (or set all lines at once in Sub rota settings). Any: no limit · Mix: E, M and no type · Early: E · Midday: M and no type · L/M: L and M · Late: L. Splits (S) only in Any, Mix, Early and Midday weeks. **Sunday:** only L duties follow the week type (Late, L/M or Any weeks); every other Sunday duty may go in any week, and only the 11:00 rest is checked. Balance weeks and Auto-fill go by the duty type given to each duty (from OmniROTA, *Tag & type* or your own types), never by its times, and never put a duty into a week of the wrong type: if there are not enough duties of a type, the day stays empty and the duties left over are listed. A duty that does not match is marked ≠. **Week types…** also shows the duties of the rota counted by type for each day and suggests how many Early, Midday and Late weeks they can fill: a week can only be Early if every day it works has an E duty for it (so Sundays with few E duties limit the Early weeks to lines with Sunday off). The lines are chosen so that a Late week is never followed by an Early week that works Sunday (no 11:00 rest from Saturday night to Sunday morning), and Early after Midday is avoided where possible. *Use these numbers* sets those lines, the rest Any. **Week types…** (Rota lines toolbar) sets many lines at once: every few lines from a start line (e.g. 2, 7, 12, 17 … as L/M) or a list such as `2, 7, 12-15`. Week types are saved in the browser, not in the RIF file.
- **Week types from the duties (Walsall rule)**: *Week types…* → *Set this sub rota* / *Set all sub rotas* gives each week its type from the duties on it: only E → Early, M (with or without untyped duties) → Midday, only L → Late, L and M → L/M, E with M or untyped → Mix, only untyped (e.g. 4 Day rotas) or anything else → Any. Splits fit Early, Midday and Mix; Sunday duties other than L, SP and RD do not count. In a garage with **Walsall rule for week types** ticked (Garages…; on by default for Walsall) this is done automatically when a rota is opened or its duties loaded, for sub rotas that have no week types yet. Change any line afterwards with its week type tag.
- **Split duties (S)**: only in Any, Mix, Early and Midday weeks (never Late or L/M), and at most one split in any 3 consecutive weeks (lines in rota order), set per sub rota in Sub rota settings; 0 means no limit, the default for SCH (school and split). 
- **Duty types**: click the type letter in the duty list to set E, M, L, S or no type for one duty, or use the **Tag & type** tab: tick duties (Shift-click for a range, *Tag all shown*), choose a type and *Assign to tagged*. *Auto* goes back to the type worked out from the times (thresholds in Main rota settings).
- **Duty type rules** (Main rota settings): S = split (break of 2:00 or more), E = signs off before 15:00, L = signs off from 22:01 (or after midnight), M = signs off from 19:30, otherwise no type. All three times can be changed.
- **Your own duty types** (Main rota settings → *Your own duty types*): add a code (1–3 letters, e.g. N), a name, what it *counts as* for week types and the split rule (E, M, L, S or no type), and optionally sign-on and sign-off time ranges. With times, matching duties get the type automatically (checked before E, M, L and S); without times you give it to duties by hand or with *Tag & type*.
- **Sub rota settings**: name, short code, start week, minimum and maximum week value, stand-by pay for SP and rest days, minimum daily rest, and whether the rota moves up, down or is static.
- **Main rota settings**: depot code, start date, rest day and stand-by codes, filename, E/M/L type times, and whether rest day pay counts in the weekly total.
- **New sub rota** builds lines from the free duties of WB, Soho, Bearwood or Oldbury.
- **Save Duties file for DAS** (saved as e.g. `WB DUTIES 131226.DIF`: depot, DUTIES, start date ddmmyy): when the rota was opened with `.DCL` files (or its `.ORL`), or `.DCL` duties were loaded, it writes a `.DIF` from them in the same format (D / L / V lines, pieces after midnight marked N, blank sign-on / sign-off written as 00.00 like OmniROTA). Otherwise it saves a copy of the loaded duty file (.DIF) with the day flags (`,,,NO,YES,…`) taken off every D line. Sunday, Mon–Thu, Friday and Saturday duties all stay; a duty that is identical on Mon–Thu and Friday (e.g. Oldbury 70xx) is written once.
- **Save for OmniROTA (.ORD)** writes the whole rota back as an OmniROTA data file named after the original with ` ROCR` added (e.g. `WB GARAGE 131226 ROCR.ORD`): all sub rotas and lines, their settings, and the duty table from the original file with any duty types you changed. It is available for rotas opened from an OmniROTA folder. Open it in OmniROTA on a copy first.
- In **Balance weeks**, *Only these lines* (e.g. `1-10, 15, 22`) balances just those weeks among themselves and leaves the rest untouched. *Don’t balance these lines* (e.g. `3, 7, 40-45`) keeps those weeks exactly as they are and balances all the others; both can be used together. **Keep** (tick box under the week type of a line in the grid) tags a week so Balance weeks never changes it; the tag is saved with the rota job.
- **Save Rota file for DAS** (saved as e.g. `WB ROTAS 131226.RIF`) writes the rota file in the same format for importing back into OmniROTA. Keys: arrows, Enter to edit, R, S, Delete, Ctrl+Z.

## Rules checked (defaults, editable under **Rules**)

| Duty type | Days | Compass | Relief |
|---|---|---|---|
| Standard | Mon–Sat | max 8:30 | min 0:38 |
| Split | Mon–Sat | 8:31 – 11:30 | min 2:00 |
| 4 Day | Mon–Sat | min 9:00 | min 0:38 |
| Standard | Sunday | max 7:00 | min 0:38 |
| 4 Day | Sunday | min 8:00 | min 0:38 |

- No splits on Sunday.
- Time on bus: straight-through duties (no relief) max 5:20; all other duties max 5:00 per piece.

How the duty type is identified:

- **Straight through**: no relief.
- **4 Day**: by duty number, set in the **4 Day duties** panel for each garage. West Bromwich: `2401-2499` (Mon–Thu), `F2401-F2499` (Fri), `5401-5499` (Sat), `790-799` (Sun).
- **Split**: any other duty with compass over 8:30 (Mon–Sat).
- **Relief** is the longest break in the duty. With three pieces, the short break is usually just a bus changeover.

The type can be changed by hand for any duty in the table.

## Publishing with GitHub Pages

1. In the repository go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and click **Save**.
3. After a minute the tool is available at `https://kieras46.github.io/Crew-duty-analysis/`.
