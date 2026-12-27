# TimeClean   (project code TCLN)
<!-- Kit v0.9 (DRAFT), roles per KIT-D029. Made from Claude_BrennanStarterKit profiles: core, matlab on 2026-12-27. Fill in every <...>; delete sections that don't apply. Keep under ~100 lines: this file loads in every session in this repo. -->

**Owner: Sean Brennan (sbrennan@psu.edu)**   <!-- The repo owner (KIT-D029): reviews and merges into main (in branch mode Claude makes its own claude/ branches, KIT-D053; in owner-commits mode the owner makes them), approves exceptions, deletions and copies between repos. Skills say "the repo owner" and mean this person. -->

**Session marker: ⏱️ TimeClean**   <!-- One icon per project, from the list in the kit README; no two projects share one (KIT-D022). Every message starts with it, then the time. A second session on this project at the same time adds its role: ⏱️ TimeClean·UI. -->

**This file and `Documents/Claude/` are this project's rules and record.** Nothing else holds project rules (no copies in a Claude app project, no stray how-we-work files). If another document disagrees with this one, say so to the user.

## Never open   <!-- KIT-D042. Files and folders Claude must never read, search, copy or check, even when asked indirectly. Each line here ALSO gets deny rules in .claude/settings.json, so Claude Code enforces it: "Read(/<path>)", "Edit(/<path>)" and "Bash(*<distinctive part of the name>*)" (a single leading / means "from the repo root"; use /<folder>/** for a whole folder). Never "//C:/...": with the colon it matches nothing (sandbox test 2026-12-07). The Read rule stops Claude's file tools and cat; only the Bash rule stops Windows type and Get-Content; the rule in the global CLAUDE.md covers everything else (scripts, MATLAB, wildcard names). Delete this section only if the repo has no such files. -->
- (none: Sean Brennan, 2026-12-27)

## Git
- GitHub: ivsg-psu/FieldDataCollection_DataCollectionProcedures_TimeClean
- **Git mode: branch mode**   <!-- "branch mode" (default: Claude commits and pushes only claude/… branches; the repo owner merges into main) or "owner commits" (opt-out: Claude never commits). The two modes differ in .claude/settings.json. To switch modes, the repo owner runs the kit's update_repo_kit.ps1 -GitMode branch (or owner): it changes this line and the settings together, keeping the repo's own rules. Details: skill git-workflow. -->
- File sizes: under 20 MB may be committed; over 20 MB goes to `LargeData/` (never committed) unless the repo owner approves an exception, recorded in `Documents/Claude/style_exceptions.md` (KIT-D030). (GitHub warns at 50 MB and refuses 100 MB.) No `LargeData/` folder yet.

## Purpose
Cleans the time stamps of data recorded by the Penn State mapping van: repeats, wrong order, gaps, different start and end times, and the match between GPS time, trigger time and ROS (recording computer) time. (from script_demo_TimeClean.m:3-43)
It was split off from the DataClean library in 2025, when that function list became too large. (from script_demo_TimeClean.m:6-8 and 229)
State: unfinished. The main function still warns "This section not complete", and one listed open problem is irregular time jumps after alignment. (from Functions/fcn_TimeClean_cleanTimeInStruct.m:1518, script_demo_TimeClean.m:376-378)
**On hold (D002): no code fixes until the sister repos can be compared.**

## Start here
- State: `Documents/Claude/handoff.md`, `work_queue.md`, `decisions.md` (the kit's start-up hook, installed on each computer, shows Claude the top of the handoff and the open work at session start).
- Paths on this computer (where this repo is, Claude's work folder `Project_TimeClean`, git, MATLAB version): `CLAUDE.local.md`, one per computer, not committed. If it is missing, ask the user and create it from the kit's template.
- Design and reference docs: `Documents/Documentation_TimeClean_<topic>.md`.
- Using the Claude app instead of Claude Code: paste `Documents/Claude/claude_app_project_instructions.md` into the app project's instructions.

## Commands
None of these was run by Claude; read the Gotchas first, since they download code and write files.
- Demo, which also installs the libraries: `script_demo_TimeClean` in the repo's top folder. By reading, it stops at line 543 in a clean workspace (W006). (from script_demo_TimeClean.m:401-464)
- Full test suite: `script_test_all_functions`, started from the repo's top folder, after the demo's install part has set the path. (from Functions/script_test_all_functions.m:53, 155)
- Main cleaning call: `fcn_TimeClean_cleanNaming`, then `fcn_TimeClean_cleanTimeInStruct`. (from Functions/script_test_fcn_TimeClean_cleanTimeInStruct.m:81-82)

## Layout (only what differs from the profile's standard)
- `Functions/`: 26 active functions, each with a test script, plus the test runner. (from the file list, 2026-12-27)
- `Functions/DEPRECATED/`: replaced functions that warn and name their successor. (from the files' first lines)
- `Functions/DEPRECATED_TO_TIMECLEAN_UNUSED/`: older functions no active code calls. (from a search for callers)
- `Data/`: example `.mat` files the tests load, and raw and merged van data. (from the test scripts' `load` lines)
- `MappingVanData/`: practice data for the demo's loading step. (from script_demo_TimeClean.m:522)
- `Documents/LapsLibrary.pptx`, `Releases/BreakDataIntoLaps_*.zip`: left from the Laps library this repo was started from. (from the file names and commit d629759)

## Single sources ("one list in one place")
- Which libraries are installed: the `dependencyURLs` list, script_demo_TimeClean.m:405-438.
- The order of the time checks and their fixes: Functions/fcn_TimeClean_cleanTimeInStruct.m:364-1625.   <!-- Other files point to the list instead of copying it (example: "what never goes to the student repo: README.md, 'What stays in this repo'"). -->

## Conventions for this repo
- Time: GPS time in POSIX seconds (since 1 Jan 1970, UTC); sampling intervals in centiseconds (hundredths of a second); ROS time arrives in nanoseconds and is converted to seconds. (from Functions/fcn_TimeClean_checkDataTimeConsistency.m:6-13, Functions/fcn_TimeClean_cleanTimeInStruct.m:870-898)
- Positions in plots: ENU (east, north, up) around an origin set by environment variables, now Pittsburgh site 1. (from script_demo_TimeClean.m:467-479) Length unit: UNCONFIRMED.
- A check returns a `flags` structure (1 = passed, 0 = failed) and the name of the `offending_sensor`. (from Functions/fcn_TimeClean_checkDataTimeConsistency.m:20-28)
- Optional inputs: `fid` says where to print (0 = nowhere, 1 = screen); a last input of -1 means fastest mode, no input checks or plots. (from Functions/fcn_TimeClean_checkDataTimeConsistency.m:41-50)
- Input checks and debugging: `MATLABFLAG_TIMECLEAN_FLAG_CHECK_INPUTS` and `MATLABFLAG_TIMECLEAN_FLAG_DO_DEBUG`. (from script_demo_TimeClean.m:505-506)

## Related repos
- Change requests to any repo go to the shared folder `%USERPROFILE%\Desktop\Claude\Requests\<that repo>\`, never into that repo (skill `change-requests`, KIT-D052).   <!-- kit line: update_repo_kit.ps1 keeps it current -->
- DataCleanClassLibrary: the library this one was split from. `fcn_TimeClean_cleanNaming` still calls its `fcn_DataClean_mergeSensorsByMethod`, but the demo does not install it (W008). (from Functions/fcn_TimeClean_cleanNaming.m:319-351)
- LoadRawDataToMATLAB: most functions call its `fcn_LoadRawDataToMATLAB_pullDataFromFieldAcrossAll`; the tests use its `..._fillTestDataStructure`. (from a search of Functions/)
- PlotRoad and GeomClassLibrary: used by `fcn_TimeClean_findNearPoints`, PlotRoad also by the sampling check (that `fcn_geometry_pointsNearPoint` comes from GeomClassLibrary is assumed from its name). (from Functions/fcn_TimeClean_findNearPoints.m:179, 246)
- DebugTools: installer, colored printing, test helpers. (from script_demo_TimeClean.m:450-461)
- Also installed by the demo: PathClassLibrary, GPSClass, LineFitting, FindCircleRadius, BreakDataIntoLaps; no call was found in the active functions by the usual name starts (`fcn_Path`, `fcn_GPS`, `fcn_Laps`), so some may not be needed. (from script_demo_TimeClean.m:412-430)

## Glossary
- GPS time: time from the GPS receivers, the most accurate. (from script_demo_TimeClean.m:16)
- Trigger time: when a sensor was told to measure, locked to the GPS pulse each second. (from script_demo_TimeClean.m:20-28)
- ROS time: the recording computer's time stamp; it can be off by milliseconds to hundreds of seconds. (from script_demo_TimeClean.m:30-37)
- `GPSfromROS_Time`: GPS time estimated from ROS time with a fitted model. (from Functions/fcn_TimeClean_cleanTimeInStruct.m:1104-1112)
- `centiSeconds`: a sensor's intended sampling interval, in hundredths of a second. (from Functions/fcn_TimeClean_checkTimeSamplingConsistency.m, header)

## Gotchas
- `fcn_TimeClean_checkDataTimeConsistency` checks nothing: every check in it is commented out (moved to `fcn_TimeClean_cleanTimeInStruct`). Do not trust it, or the 7 test scripts that call it (W002). (from its lines 151-179 and 283-974)
- Running `fcn_TimeClean_cleanTimeInStruct` can overwrite tracked example data in `Data/`: lines 1002-1006 and 1558-1562; line 1213 saves a new debug file there, then stops with an error (W009).
- `script_test_all_functions` adds its output to the tracked file `script_test_fcn_TimeClean_all_stdout.txt`, now 7.6 MB. (from Functions/script_test_all_functions.m:52-53)
- The demo's installer downloads the latest release of each library, deletes older copies in `Utilities/`, and copies itself over `Installer/fcn_DebugTools_autoInstallRepos.m` (expected: commit it, kit L006). (from that file:300-401)
- The README describes the Laps library, not this one, and names a demo, `script_demo_Laps`, that is not here (W010). (from README.md:25, 123)
- `Functions/DEPRECATED/fcn_DataClean_cleanTime_OLD.m` names its function `fcn_TimeClean_cleanTime` inside; MATLAB goes by the file name. (from its line 1)
