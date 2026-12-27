# Work queue: TimeClean   (updated 2026-12-27)
Next IDs: Q005 · S001 · W016 · D003 · T001 · B001 · L001 · R001
<!-- Kit v0.9. The kit's startup hook shows Claude this file from the top down to the Item notes, Finished or Done section, each line cut at about 260 characters: keep the important parts near the top, and every card shown (the start-up text ends with "cut for length" when it is not; long sections go below Item notes). The priorities are cards: skill session-handoff and its cards.md (template, fields, rules; Kit W084). Claude updates the ID ledger in the same edit that assigns an ID. -->

## Goals
*Two to five goals: what will be true, for whom, and what shows it is reached. Every card names one. Claude drafts them marked (draft); the user confirms.*
- **G1 (draft) Time stamps of mapping van data come out clean, and every check that says "passed" was really made.** Done when: the full test suite passes, and no check is commented out or set to "passed" without a test, except those Sean approved.
- **G2 (draft) A new user can install this library and run its demo from a fresh copy.** Done when: the demo runs to its end from a fresh copy, leaves tracked files unchanged, and the README describes this library.

## Names
*Names a cold reader (who knows the user's projects but not this session) would not know.*
- **Time check function**: `fcn_TimeClean_checkDataTimeConsistency`, once the home of all time checks.
- **Main cleaning function**: `fcn_TimeClean_cleanTimeInStruct`, which now holds the checks, each next to its fix.
- **Rounding check**: does ROS time, rounded to the sensor's sampling interval, match the trigger time?

## Priorities
*As of: 2026-12-27 05:40*
*One card per topic, its open W- and T-items inside, ranked in the user's order (#1 first); 7 cards or fewer recommended. Only this repo's own work. Fields and rules: skill session-handoff, cards.md.*

### #1 Every time check that reports "passed" was really made
*The checks moved in November 2025 from the time check function into the main cleaning function. The old function now checks nothing, and a few checks in the new place are off or incomplete. All of this comes from reading; nothing was run.*
- **Status:** Paused
- **Goal:** G1
- **What:** Settle what happens to the emptied function, the switched-off rounding check, and three weak spots in the main cleaning function.
- **Why:** Other work may trust data marked as clean when a check was never made.
- **How:** One small test per item first; then the fix.
- **Then:** Sean reviews and merges.
- **Next by:** Sean
- **Next:** Answer Q002 and Q003, once the related repos can be compared.
- **Sean's part:** Light: two answers
- **Duration:** Claude 1 h, Sean 10 min
- **Can start:** when Sean lifts the hold on code fixes
- **Waits on:** Sean's word (D002: no code fixes until the repos are compared)
- **As of:** 2026-12-27 05:40
- **W-items:**
  - W014 (Claude, waiting): the code states what ROS_Time means, when the data was made or when it arrived in the bag. No function says it now, and the model fitted on GPS sensors is applied to all sensors (cleanTimeInStruct lines 1097, 1443), so a mix shifts the others; next: compare one sensor's GPSfromROS_Time with both kinds of ROS_Time
  - W015 (Claude, waiting): the repeated-values check says "repeats" only for repeats; now one NaN among good values also fails it (checkIfFieldHasRepeatedValues line 241); next: call it with [1 2 NaN 4]'
  - W002 (Claude, waiting): the emptied time check function is retired or restored, and the 7 test scripts that call it work; next: run its test script, expected to stop at line 29 because `offending_sensor` is never set
  - W003 (Claude, waiting): the rounding check is on again, or its removal is recorded (cleanTimeInStruct lines 1149-1174); next: run it on `ExampleData_cleanData3.mat` and see which sensors fail
  - W004 (Claude, waiting): two results are tested as their names say: `ROS_Time_calibrated_to_GPS_Time` is set to 1 with no test (line 1101), and `..._start_end_across_all_sensors` looks at GPS sensors only, with 0.05 s at first and 0.005 s after a fix (lines 1479, 1521); next: feed it a non-GPS sensor that starts 1 s late
  - W005 (Claude, waiting): gaps in GPS time are filled once, not twice (lines 677-700); next: compare the data after one fill and after two

### #2 The demo runs from a fresh copy and changes no tracked file
*By reading, the demo stops early in a clean workspace, calls functions that are not in this repo, and the main cleaning function writes over example data that is under version control.*
- **Status:** Paused
- **Goal:** G2
- **What:** Fix the demo's order and its missing functions, and stop the writes into `Data/`.
- **Why:** A new user meets the demo first, and a changed example file silently changes the tests.
- **Next by:** Sean
- **Next:** Lift the hold on code fixes (D002).
- **Sean's part:** Light: one word
- **Duration:** Claude 1 h, Sean 5 min
- **Can start:** when Sean lifts the hold on code fixes
- **Waits on:** Sean's word (D002)
- **As of:** 2026-12-27 05:10
- **W-items:**
  - W006 (Claude, waiting): `fid` is set before its first use (script_demo_TimeClean.m, used at 543, set at 551); next: run the demo's first part in a clean workspace
  - W007 (Claude, waiting): the demo calls only functions that exist; four `fcn_TimeClean_` functions at lines 1268, 1277, 1346, 1385 are not in this repo, and it never calls the main cleaning function; next: find their present names (LoadRawDataToMATLAB is likely)
  - W008 (Claude, waiting): `fcn_TimeClean_cleanNaming` finds its merge function; it calls `fcn_DataClean_mergeSensorsByMethod` (lines 319-351), which is neither here nor installed; next: run it on data with unmerged sensors
  - W009 (Claude, waiting): the main cleaning function writes nothing into `Data/` unless asked (lines 1002, 1199, 1558: `if 1==1`); next: run its test, then `git status`

### #3 The repo's front page and files are about TimeClean
*The repo was started as a copy of the Laps library, and its README still describes that library.*
- **Status:** Paused
- **Goal:** G2
- **What:** A README for this library, and a decision on leftover and large files.
- **Why:** A reader of the README learns about a different library.
- **Next by:** Sean
- **Next:** Answer Q004 (the 25 MB data file).
- **Sean's part:** Light: one answer, then reading the new README
- **Duration:** Claude 1 h, Sean 15 min
- **Can start:** when Sean lifts the hold
- **Waits on:** Sean's word (D002)
- **As of:** 2026-12-27 05:10
- **W-items:**
  - W010 (Claude, waiting): the README describes TimeClean, its functions and its demo; next: draft the Purpose part from the demo's header
  - W011 (Sean, light): leftovers are kept or removed: `Documents/LapsLibrary.pptx`, two Laps `.zip` files in `Releases/`, and the 7.6 MB test output file that every test run adds to; next: list them with sizes

## Waiting on the user
*Only what is still undecided or untested; answered items come off as soon as they are read. A BUG answer closes the test and the fix becomes a card.*
### Questions
*Self-contained: files, items, options (recommended first), what each leads to. Asked in the Kit's chat, not here (report SETUP_TimeClean.md).*
- **Q001** Are these two draft goals for TimeClean right? G1: mapping van time stamps come out clean, and every check that says "passed" was really made. G2: a new user can install the library and run its demo from a fresh copy. (A) Yes, both. (B) Yes, with changes Sean names. (C) No, Sean states others.
- **Q002** `fcn_TimeClean_checkDataTimeConsistency` checks nothing since 30 Nov 2025: its checks were moved into `fcn_TimeClean_cleanTimeInStruct`. What should become of it? (A) Decide after the comparison with DataCleanClassLibrary; until then nobody relies on it. (B) Retire it to `DEPRECATED/` and point the 7 test scripts that call it to the single checks. (C) Restore it as a check-only function, for checking data without changing it. (W002)
- **Q003** The check that ROS time, rounded to the sampling interval, matches the trigger time is commented out in both functions since 30 Nov 2025. Was that on purpose? (A) Not sure: Claude first runs it on the example data and shows which sensors fail. (B) Yes, leave it off; Claude records why. (C) No, switch it on again. (W003)
- **Q004** `Data/MappingVan_DecisionMaking_03132020.mat` is 25 MB, over the kit's 20 MB limit, and already in the repo's history. (A) Approve it as an exception, recorded in `style_exceptions.md`. (B) Move it to `LargeData/`, not committed; the history keeps the old copy. (W011)

### Tests to run
*T-step ranges and the design file they are in.*
- none

## Bugs (open)
*Full B-items are kept here until closed (skill debugging).*
- none proven; suspected ones are W002 to W009, each with the small test that would settle it

## Rules learned (to place into the kit)
*`L### (<who>, YYYY-MM-DD HH:MM) "<their words>" → proposed layer: global / skill / project`*
- none

## Item notes
*Longer records of cards, by ID, when a card would grow too long.*
- **W002:** test scripts that call the emptied function: its own, and those of convertROSTimeToSeconds, correctTimeZoneErrorsInGPSTime, recalculateTriggerTimes, sortSensorDataByGPSTime, trimDataToCommonStartEndGPSTimes, trimRepeatsFromField. The comment at cleanTimeInStruct line 309 ("the following sections need to be deleted later") says the opposite of the November move.

## Finished (newest first)
- 2026-12-27 W013 REQ_DataCleanClassLibrary_W011 answered by reading: the save over example data is still here (W009), the stop on repeated values is not, no active function handles the Ouster LiDAR by name, and nothing uses Bag_Time.
- 2026-12-27 W012 Written-on dates, first authors and git hashes of every function sent as an added request (REQ_TimeClean_W012), asked for by the Kit's session.
- 2026-12-27 W001 List of every function sent to DataCleanClassLibrary as a request (REQ_TimeClean_W001).
- 2026-12-27 Repo set up for Claude: `CLAUDE.md` filled in from the code, records drafted (skill bc-setup).
- 2026-12-27 Project set up from Claude_BrennanStarterKit (core, matlab).
