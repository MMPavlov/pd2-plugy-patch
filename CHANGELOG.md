# Changelog

The script prints its version at the top of the window when it runs.
If you're helping someone, ask which version they have first.

Versioning: **MAJOR** changes what gets written into the DLL, **MINOR** adds
features or usability changes, **PATCH** is fixes only.

## 10.0.0 — 2026-12-23

**9.0.0 is withdrawn: its `D2Common.dll` change crashed PlugY page switching.**
10.0.0 keeps 9.0.0's D2GL HD Text tooltip fix and takes the D2Common change back.

### Fixed
- **`ACCESS_VIOLATION` in `PlugY.K_Chain3.dll` when changing stash pages (9.0.0).**
  With 9.0.0 installed, clicking Next/Previous page in the stash crashed as soon as
  the page changed (`UNHANDLED EXCEPTION: ACCESS_VIOLATION (c0000005)`, fault in
  `PlugY.K_Chain3.dll`, `edx=1ACh`). Confirmed live on the 2026-11-23 build
  (`E7EEC256`): it happened with the v9 `ProjectDiablo.dll` + v9 `D2Common.dll`
  (`A85CD144`), and also with the stock `ProjectDiablo.dll` + v9 `D2Common.dll`;
  with stock `D2Common.dll` (`59FA5928`) page switching worked (`Shared Page 2 → 3
  → 4 → 3`). The cause was 9.0.0's `16Ch → 1ACh` player-data change in
  `D2Common.dll`.
- **9.0.0-patched `D2Common.dll` is put back to stock.** `Run-Patch.bat` from 10.0.0
  recognises the 9.0.0 bytes (`AC`/`6B` at D2Common's signature 11 site) and
  restores the stock 1.13c file: from `D2Common.dll.stock-backup` when it's a clean
  copy of the same site, otherwise by writing `16Ch`/`5Bh` back in place. `-Restore`
  does the same. A stock `D2Common.dll` is left alone (a file that doesn't match the
  pattern no longer stops the patch).

### Changed
- **Major bump: bytes written change** — `D2Common.dll` is no longer modified.
  `ProjectDiablo.dll` output is identical to 9.0.0 (same hashes), so a 9.0.0-patched
  `ProjectDiablo.dll` stays current and only `D2Common.dll` is put back; DLLs
  patched by 8.0.0 or older are upgraded from `ProjectDiablo.dll.stock-backup` as
  before. Launcher (`6.2.0`) and `PD2-Diag` are unchanged.
- **Known quirk again:** PlugY's stash page number can start at 6 instead of 1
  (PD2's player-data fields at `+16Ch..+177h` overlap PlugY's data). 9.0.0's fix
  attempted in D2Common and is withdrawn; the extra pages are harmless.

### Checked
- Offline on D:'s stock DLLs (`ProjectDiablo` `E7EEC256`, `D2Common` `59FA5928`):
  fresh patch → `5483D24C` PD2, D2Common untouched; re-run `ALREADY PATCHED`;
  `-Restore` both identical; upgrade from v8.0.0 → same as fresh; v9-patched state
  (PD2 + D2Common `A85CD144`, with backups) → `D2Common.dll` back to `59FA5928`
  and PD2 stays `5483D24C`, re-run `ALREADY PATCHED`; v9 D2Common only + stock PD2
  → both correct; v9-patched D2Common with no backup → reverted in place; v9 state
  with no backups at all → fails before writing anything; non-1.13c D2Common → left
  untouched, PD2 patched. (v10's DLL output is the same state as live-tested below.)
- In game on D: (2026-11-23 build `E7EEC256`, D2GL `-3dfx`, `hd_text: true`):
  patched `ProjectDiablo.dll` + stock `D2Common.dll` — stash opened, page labels
  read `Shared Page 2 → 3 → 4 → 3` and pages changed without a crash; Gems/Runes
  categories switch when the button is clicked (the earlier "category click"
  failures were clicks landing between the buttons); an equipped item showed one
  augmented HD tooltip, no second plain one.
- Not re-run in game: the full page-2 → category → Save & Exit → new game item
  check (the stash-restore gate is unchanged from 8.0.0; the 10.0.0 DLL output is
  the state tested above).

## 9.0.0 — 2026-12-23 (withdrawn)

Fixes two remaining problems with the patch active: D2GL's **HD Text** (`-3dfx`)
made D2 draw a second plain item tooltip behind PD2's augmented one, and PlugY's
stash page number started at **6 instead of 1** (with extra PlugY pages created).

### Fixed
- **Second plain tooltip with D2GL HD Text.** On Season 14 the injected panel code
  already hid D2's mouse position (`MouseX`/`MouseY` = 7FFFh) from D2's own panel
  draw (`D2Client+0x99440`), so D2 would not print its plain tooltip next to PD2's.
  With D2GL's HD Text on, D2's tooltip still appeared behind PD2's. The code now also
  pushes, clears and restores D2Client's hovered item (`selected_item`,
  `D2Client+0x11BC38`) around that draw, so D2 builds no tooltip of its own; PD2's
  renderer draws the single augmented (HD) tooltip. `Test-HidesItem` checks the
  three new instructions so DLLs patched by 8.0.0 or older are detected as older
  and upgraded from `ProjectDiablo.dll.stock-backup`.
- **PlugY stash page number starting at 6 instead of 1.** PlugY 14.03 reads
  D2Common's `16Ch` player-data size immediate (`D2InitPlayerData+0x49`) and puts
  its `PYPlayerData` (1Ch bytes) at `playerData+16Ch`; PD2 also uses
  `playerData+16Ch`, `+170h` and `+174h` (tick threshold, flag, counter), so PD2's
  counter was PlugY's `nbSelfPages` and PlugY created extra pages. The patch now
  also edits `D2Common.dll`: `mov edx,16Ch` → `1ACh` and `mov ecx,5Bh` (the zeroed
  dwords) → `6Bh`, moving PlugY's data to `playerData+1ACh` past PD2's fields.
  PlugY's wrapper adds its 1Ch bytes (total `1C8h`, same Fog memory class as
  `188h`). Found by signature (`BA 6C 01 00 00 E8 … 8B F8 89 7E 14 33 C0 B9 5B 00
  00 00 F3 AB`; patched `AC`/`6B`), not a hardcoded offset. `D2Common.dll` is
  backed up as `D2Common.dll.stock-backup`; `-Restore` restores both DLLs (and
  reverts the two D2Common constants if its backup is missing). Mixed states are
  handled: a current `ProjectDiablo.dll` with stock `D2Common.dll` gets only the
  D2Common part, and vice versa.

### Changed
- **Major bump: bytes written change.** Season 14 `ProjectDiablo.dll` code is now
  565 bytes in 73 caves (was 543 in 70); Season 13 output is unchanged (57 bytes in
  8 caves, byte-identical). `D2Common.dll` is now modified as well (8 bytes at the
  signature-matched site). Existing 8.0.0/7.0.1 DLLs are upgraded from
  `ProjectDiablo.dll.stock-backup`; restore refuses a cross-build ProjectDiablo
  backup as before. Launcher (`6.2.0`) and `PD2-Diag` are unchanged.

### Checked
- `dist\test-patcher.ps1` green on Season 14 `6C30A1DC` (E: stock backup), Season 14
  2026-11-23 `E7EEC256` (D: stock backup), and Season 13 `538A77B7`: fresh patch
  (both DLLs changed), re-run `ALREADY PATCHED` unchanged, restore identical for
  both DLLs, upgrade from v2.2.0 and v8.0.0 identical to fresh, backup kept.
- Extra offline states: current PD2 + stock D2Common (`finishing it`) → patches
  D2Common only, PD2 unchanged; patched D2Common + stock PD2 → patches PD2, D2Common
  unchanged; restore with `D2Common.dll.stock-backup` deleted → both restored
  identical; corrupted D2Common signature → fails before writing anything.
- In game on E: (Season 14 `6C30A1DC`, TestBarb, D2GL `-3dfx` with `hd_text: true`):
  stash page shows `Shared Page 1`, next/prev steps `2 → 3 → 4 → 3`; hovering the
  Horadric Cube and stash items shows one HD PD2 tooltip (no second plain tooltip);
  TestBarb loaded and saved repeatedly with the patched D2Common.
- Not tested live: Season 13 game; D: 2026-11-23 build live (its install fails to
  load characters even with stock DLLs, and its `pd2data.mpq` differs from E:'s);
  the full page-2 → category → Save & Exit → new game item check was not re-run this
  time (the stash-restore gate is unchanged from 8.0.0).

## 8.0.0 — 2026-12-21

Fixes a **Save & Quit crash introduced by 7.0.1** on Season 14. 7.0.1's
stash-restore gate called PD2's stash function and then returned, leaving the
gate's own return address on the stack above the call's four arguments. Whenever
the gate skipped the page switch — saving and quitting without a PD2 category
selected, for example from the Stash category — the original function got its
arguments shifted by one word: the D2Game stash routine treated the wrapper's EBX
instead of the player unit as the player (`[unit] != 0`, so `edi = 0`) and called
`strncpy(buf, 0x1D, 50)`, faulting in `Storm.dll` at `6FC2B0CB` (RVA `0x3B0CB`)
with an ACCESS_VIOLATION. The gate also did `add esp,4` after the page-switch
call, which is `stdcall` (`ret 4`) and already pops its argument.

Reported from the Season 14 2026-11-23 build (`ProjectDiablo.dll` 5,253,632 bytes,
SHA-256 `E7EEC2564811C7B3…`; 7.0.1 patched it to `0167227BD0F1D10E…`) launched
through `Launch-PD2-PlugY.bat`; without the patch the game runs.

### Fixed
- **Stash restore gate tail-jumps to PD2's stash function** (`jmp` instead of
  `call` + `ret`), so the function gets the wrapper's return address and its four
  arguments where it expects them. Removed the extra `add esp,4` after the
  page-switch call (`ret 4` already pops the pushed page argument); `popad` now
  restores the right registers on both paths.
- **7.0.1-patched DLLs are upgraded, not reported as current.** `Test-StashRestore`
  now also requires the gate's `jmp` to the original stash function, so
  `Run-Patch.bat` says *patched by an older version of this script - upgrading* and
  re-patches from `ProjectDiablo.dll.stock-backup` (backup kept).

### Changed
- **Major bump: the bytes written into `ProjectDiablo.dll` change** (the Season 14
  stash gate; 543 bytes in 70 caves instead of 547). A Season 14 DLL patched by
  7.0.1 or older is upgraded from `ProjectDiablo.dll.stock-backup`; restore still
  refuses a cross-build backup. Season 13 output is unchanged and byte-identical to
  3.1.0–7.0.1, so `ALREADY PATCHED` still holds on Season 13.
- Launcher (`6.2.0`) and `PD2-Diag` are unchanged; their banners still say 6.2.0.

### Checked
- `dist\test-patcher.ps1` on Season 14 (`ProjectDiablo.dll.stock-backup`,
  `6C30A1DC…`) and Season 13 (`ProjectDiablo.dll.stock-538A77B7`): fresh, re-run
  `ALREADY PATCHED`, restore identical, upgrade from v2.2.0 identical to fresh.
  Season 13 fresh output is byte-identical to 7.0.1's (`4B296C6DFBA3E8FA…`).
- Season 14 2026-11-23 build (stock `E7EEC2564811C7B3…`, 5,253,632 bytes, from
  `D:\D2\Diablo 2\ProjectD2`): fresh patch `SUCCESS` → `5D9068D80F9E4B39…`; re-run
  `ALREADY PATCHED`; restore identical; a 7.0.1-patched copy (`0167227BD0F1D10E…`)
  is detected as older and upgraded to the same `5D9068D80F9E4B39…`, backup kept.
- Disassembled the fixed gate on that build, following every cave link: skip paths
  land on `popad`, then `jmp 0x1036E9C0`; the page-switch call is `ret 4` with no
  `add esp,4`. Cross-checked the 7.0.1 crash stack (`D2261221.txt`): the shifted
  arguments explain the non-player `ESI` and the `Storm.dll` fault exactly.
- **In game: not yet run.** The Save & Quit path and the stash-page test still need
  a run on the 2026-11-23 build.

## 7.0.1 — 2026-12-12

Fixes items on PlugY's shared pages moving to the first page. Put something on
PlugY page 2, open a PD2 category (Gems, Runes, …), close the stash and leave the
game: in the next game those items were on page 1. PlugY owns pages 1–10; PD2's
categories are pages 11–17. Switching to a category makes PD2 save PlugY's current
page as its own page 1. Leaving the stash on a category never switched back, so
PlugY no longer saved that page and PD2 saved it in `shared.stash` instead.

### Fixed
- **Closing the stash on a PD2 category returns to the Stash category first.** The
  patch now redirects the call PD2 puts around D2's stash open/close function. With
  PlugY and a category selected, it switches PD2's page back to 1 **before** D2's
  function runs. That restores PlugY's page to the live stash first, so the close
  function saves it on its own page and PD2 does not copy it into its own page 1.
  Opening the stash again shows the Stash category (PlugY's page buttons), not the
  category left open before.
- **7.0.0 test build:** it did the same switch *after* D2's stash function. In game
  that was too late: after `page 2 → Gems → close → save & exit` the next character
  load closed to the desktop and PlugY page 2 came back empty. The save was restored
  from the backup and the switch moved before the call. 7.0.0 was never released.

### Changed
- New signature 10 and a new injected gate; the hook table is unchanged (the gate
  is a direct call redirect, like the file switch). Season 13 still produces
  byte-identical output to 3.1.0–6.2.0. A Season 14 DLL patched by 6.0.x or the
  7.0.0 test build is upgraded from `ProjectDiablo.dll.stock-backup`.

### Checked
- Fresh patch, re-run (`ALREADY PATCHED`), restore (file matches the stock DLL),
  and upgrade from 6.0.1 and from the 7.0.0 test build (result matches a fresh
  7.0.1 patch) on the Season 14 Patch #2 maint2 build in
  `E:\D2\Diablo 2\ProjectD2`.
- Fresh patch and re-run on the Season 14 builds `37D7CC4C`, `743353FC` and
  `81896301`.
- Season 13 (`538A77B7`) output is byte-identical to 6.2.0's.
- The injected gate was disassembled in the patched DLL and its branches followed
  by hand.
- **In game** on the Season 14 Patch #2 maint2 build (D:\D2\Diablo 2\ProjectD2):
  page 2 -> Gems -> close stash -> save & exit -> new game. Page 2 stayed on
  page 2 and the new game loaded normally. (The 7.0.0 test build, by contrast,
  corrupted the save and the next character load closed to the desktop.)

## 7.0.0 — 2026-12-12 (withdrawn test build)

First attempt at the same fix. It ran the page switch after D2's stash function
instead of before it; in game that corrupted the save (the next character load
closed to the desktop) and lost PlugY page 2. Replaced by 7.0.1 before release.

## 6.2.0 — 2026-11-12

The patch and the launcher are unchanged apart from their version number. What's
written into `ProjectDiablo.dll` is byte-identical to 6.0.1 and 6.1.0.

### Added
- **`PD2-Diag.bat` / `PD2-Diag.ps1`: a report for when the game won't start through
  PlugY**, for example PlugY's own `EXCEPTION_ACCESS_VIOLATION` box or `Read process
  memory failed`. It writes `PD2-diag.txt` in the game folder and changes nothing else.
  The report covers:
  - the game's programs and DLLs: sizes, dates, hashes, header fields, and whether each
    matches PD2's own file list (`local_metadata.json`);
  - `PlugY.ini`'s launch settings and the command line `PlugY.exe` gives the game;
  - the end of `PlugY.log` and of D2's own log;
  - compatibility mode and exploit protection for the game, the antivirus Windows
    knows about, and `Game.exe`/`PlugY.exe` crashes in Windows' Application log;
  - three starts of `Game.exe` the way `PlugY.exe` does it, as its debugger: where
    `D2gfx.dll` loaded, whether `PlugY.exe` would accept it, and if not, where the first
    access violation is. When `PlugY.exe` would accept it, the game is closed before any
    of its own code runs.

  The Windows user name, profile folder and computer name in the report are replaced by
  `%USERNAME%`, `%USERPROFILE%` and `%COMPUTERNAME%`.
- README, Troubleshooting: what PlugY's `EXCEPTION_ACCESS_VIOLATION` box means.

### Checked
- The report on a copy of a Season 14 game's programs (Single Player Plus 14.0.2 on
  Patch #2 maint2): 3 starts, each accepted and closed at `D2gfx.dll`, with no game
  process left.
- The other two outcomes with a test program:
  - a `D2gfx.dll` loaded away from 6FA80000 is reported as *Read process memory
    failed*, with the module in its place;
  - an access violation is reported with its address and module.
- The rest of the report, read-only, on a real game folder.
- Launcher and patcher: only the version number changed.
- Not yet tried on a machine that shows the error.

## 6.1.0 — 2026-11-11

The patch itself is unchanged: what's written into `ProjectDiablo.dll` is byte-identical
to 6.0.1, so a DLL patched by 6.0.x stays `ALREADY PATCHED`.

### Added
- **The launcher adds `-plugy` when `PlugY.ini` doesn't have it.** PD2 needs `-plugy` on
  its command line to know PlugY is there. Without it, the patch can't hide PD2's stash
  page tabs (P, I–IX), which then show behind PlugY's page buttons, and gems and runes
  go into PD2's own `pd2_shared.stash`. `PlugY.exe` adds `Param=` from the `[LAUNCHING]`
  section of `PlugY.ini` to the arguments it's given. So when `Param=` has no `-plugy`,
  or there's no `PlugY.ini`, both launchers (normal and testing) pass `-plugy` to
  `PlugY.exe` themselves and say so. Only the exact lowercase `-plugy` counts as already
  there; a second one does no harm.

### Changed
- `Patch-PD2-PlugY.ps1` reports 6.1.0 too (no functional change).
- README, Troubleshooting: PD2's tabs showing behind PlugY's page buttons, and testing
  mode missing a Season 14 runeword (Jealousy) because of older tables in
  `ProjectD2\data\global\excel`.

### Checked
- The launcher, with a stand-in `PlugY.exe` that records its command line, started from
  64-bit PowerShell (it hands over to 32-bit PowerShell itself) in 11 cases: `Param=`
  with and without `-plugy`, `-PlugY` in other case, no `PlugY.ini`, `-plugy` only in
  another section or commented out, lowercase section and key names, an empty `Param=`,
  testing mode, `-plugy` given in `-GameArgs`, and a copy of a real `PlugY.ini`. Also
  `Launch-PD2-PlugY (testing).bat` started through `cmd.exe`.
- The patcher on the Single Player Plus 14.0.2 DLL and on Patch #2 maint2: a fresh patch
  gives the same DLL as 6.0.1, and a DLL 6.0.1 patched says `ALREADY PATCHED`.
- Not tried in game.

## 6.0.1 — 2026-11-04

Fix only. What's written into `ProjectDiablo.dll` on the builds 6.0.0 supports is
byte-identical to 6.0.0, so a DLL 6.0.0 patched stays `ALREADY PATCHED`.

### Fixed
- **Season 14 Patch #2 (1 Nov) and Patch #2 maint1 (4 Nov UTC): `FAILED: signature 7`.**
  PD2's 14th check for PlugY (one of the 14 around its material storage) was compiled
  with a `mov eax,[esp+0Ch]` between the `cmp` and its `jne`. The scan for the checks
  stepped over only one `mov` there: `mov [ebp-18h],eax`, on the 6th check. It now steps over
  one `mov` to or from `[ebp+d8]` or `[esp+d8]` in any check (neither changes the
  flags). The rest of the 18 checks, and everything else, are found as on the hotfix.
  On these builds the `mov` stays and only the `jne` becomes nops, as on the others.
- Launcher reports 6.0.1 too (no functional change).

### Checked
- 204 offline checks: 6.0.0's suite plus Patch #2 and Patch #2 maint1, the two
  builds taken from the Khazra89 mirror (`S14P2`, `S14P2M1`):
  - On both: fresh patch, re-run, restore, upgrades from 3.1.0, 4.0.0, 5.0.0 and the
    test builds, the independent verifier and the emulator (also relocated).
    6.0.0 refuses both with signature 7 and leaves them untouched (the reported error).
  - On every earlier build: byte-identical to 6.0.0, and a 6.0.0-patched DLL is
    `ALREADY PATCHED`.
  - Patch #2 maint1 with an unknown instruction between a check's `cmp` and `jne` is
    refused with signature 7.
- Not tried in game on Patch #2 or maint1.
- 2026-11-10, no change to the patch: also checked on Patch #2 maint2 (built 4 Nov
  18:21 UTC) and on the Single Player Plus mod's 14.0.2 DLL (the Patch #1 build plus the
  mod's own 35 bytes and `.uber` section). On both: fresh patch, re-run, restore, patch
  again, the independent verifier and the emulator. The patch's 859 bytes don't touch
  the mod's changes. Not tried in game on either.

## 6.0.0 — 2026-10-28

Major version: what's written into `ProjectDiablo.dll` on Season 14 changed. Season 13
output is byte-identical to 3.1.0–5.0.0.

### Fixed
- **Season 14: PD2's stash categories work with PlugY.** Gems, runes and other materials
  can be put into Gems, Runes and the other categories, and taken out. The Stash
  category stays PlugY's: its pages and its buttons. Two things were in the way:
  - **PD2's own stash clicks.** PD2 has its own handlers for the stash's left click,
    right click, left release, mouse move, Esc and Space, in D2Client's stash message
    table (`D2Client+0xDBDB8`, hook records 52–57). Up to 5.0.0 the patch left them out,
    because they replace the D2 handlers PlugY's page buttons hook into. Each of those
    rows now gets a small switch (hook-table slots 16–21): D2's handler on the Stash
    category, PD2's on the others. It uses the same Stash-tab check as 5.0.0. The
    records are found at run time; the left click must be among them ("signature 6").
  - **PD2's PlugY mode.** With PlugY, PD2 turns its material storage off: it skips
    depositing, taking out, showing the counts, and saving and loading them. It checks
    for PlugY in 18 places around its stash. The 14 around its material storage now
    have their jump turned into nops. The 4 around its own stash pages (switching them,
    putting items on them) stay, so PlugY keeps the Stash category ("signature 7").
- **Materials saved apart from PD2's own shared stash.** PD2 keeps materials in
  `pd2_shared.stash`, together with its own shared stash pages, which PlugY replaces.
  Under PlugY, the 7 calls that build the path of that file and of
  `pd2_shared.compendium` now go through a file switch that skips the name's first 4
  characters. So with PlugY, materials are kept in `Save\shared.stash` and
  `shared.compendium` (hardcore `hc_…`), and PD2's own files are never touched
  ("signature 8"). Without PlugY nothing changes.
- **PD2's stash page tabs hidden under PlugY.** PD2's tabs along the top of the stash
  (P, I–IX) were drawn behind PlugY's page buttons, and did nothing with PlugY. PD2's
  panel draw already skips them on the categories. Its check for that now calls a tabs
  check, which also skips them under PlugY ("signature 9"). Without PlugY they're drawn
  as before.
- A Season 14 DLL patched by 5.0.0, an older version or an earlier 6.0.0 test build is
  upgraded automatically from the backup.
- The first 6.0.0 test build (the switches alone) was tried in game: nothing went in.
  That's how PD2's PlugY mode was found.

### Changed
- The code-cave search now collects up to 128 gaps (was 64); Season 14 now needs 60.
  The first 35 hold exactly what 5.0.0 wrote there.
- Launcher reports 6.0.0 too (no functional change).

### Checked
- 144 offline checks on Season 13 (`579987ED`, `538A77B7`), Season 14 (open beta, launch,
  hotfix) and the Single Player Plus 14.0.1 DLL:
  - On each: fresh patch, re-run, restore.
  - On Season 13: byte-identical to 3.1.0, 4.0.0 and 5.0.0.
  - On Season 14: every byte 5.0.0 writes is kept, except its end of table.
  - Upgrades from 3.1.0, 4.0.0, the 5.0.0 test build, 5.0.0 and both earlier 6.0.0
    test builds (and pre-release 4.0.0 builds) all match a fresh patch.
  - On the Single Player Plus DLL, the mod's own changes and PD2's file names are
    untouched.
  - Refusals: a build without PD2's left-click handler record ("signature 6"), with its
    page check changed ("signature 7"), without its shared-stash file name
    ("signature 8"), or without its stash tab image ("signature 9"), and a D2Client
    whose stash message table differs.
- An independent disassembler check, on every build, confirms:
  - each switch, its record and both handlers;
  - the 18 PlugY checks: 14 with nops, 4 untouched;
  - the 7 file calls, the file switch, and the names it gives under PlugY;
  - the tabs check.
- In a CPU emulator, at the usual address and relocated:
  - the switches reach D2's handler on tabs 0–9 and PD2's otherwise;
  - the file switch passes PD2's names through without PlugY and the shortened ones
    with it;
  - PD2's own tab draw skips the tabs under PlugY or when its own flag is set, and draws
    them otherwise;
  - return address, argument and registers are kept in both.
- **Tested in game** with PlugY 14.03, on the Single Player Plus 14.0.1 DLL (Season 14
  launch build):
  - gems go into Gems and come back out;
  - a deposited one was saved in `Save\shared.stash`, which holds no items, and PD2's
    `pd2_shared.stash` wasn't touched;
  - PD2's P, I–IX tabs are gone;
  - PlugY's page buttons still work on the Stash category.

## 5.0.0 — 2026-10-27

Major version: what's written into `ProjectDiablo.dll` on Season 14 changed. Season 13
output is byte-identical to 3.1.0–4.0.0.

### Added
- **Season 14: PlugY's stash page buttons only on PD2's "Stash" category.** PD2's
  Season 14 stash has categories down the left (Stash, Gems, Runes, Misc, Maps, Ubers,
  Uniques, Sets). On the others PD2 shows its own storage, but PlugY's buttons stayed
  on top, and clicking them still turned PlugY's pages behind it. Now they're neither
  drawn nor clickable there.
  - Drawing: before redrawing PlugY's buttons, the panel code calls PD2's own check
    for the Stash category (PD2's stash tab 0–9 are its pages, 10 and up the
    categories), found by signature.
  - PlugY's own draw: one more hook, on the call D2's stash draw makes right before
    the one PlugY took over to draw its buttons (`D2Client+0x99A4A`, D2's item draw).
    On any category but Stash it makes that call, then D2's own call that PlugY took
    over, and returns past PlugY's. Without it, PlugY's buttons, drawn under PD2's
    frame, still showed above its top edge on the categories.
  - Clicks: one more hook, on the hit test that D2's stash mouse-down handler calls
    right before PlugY's button check (`D2Client+0x9B887`). On any category but Stash
    it makes that call, then D2's own call that PlugY took over, and returns past
    PlugY's check: what D2 does without PlugY. Item clicks in the stash and inventory
    still work. PlugY's mouse-up only acts after its own mouse-down, so it isn't hooked.
- A Season 14 DLL patched by 4.0.0 (or by the first 5.0.0 test build, which had no
  draw hook) is upgraded automatically from the backup.

### Changed
- The code-cave search now collects up to 64 gaps (was 24); the Season 14 code now
  needs 35. Season 13 still uses the same first gaps.
- Launcher reports 5.0.0 too (no functional change).

### Checked
- 77 offline checks: fresh patch, re-run, restore, and upgrades from 2.2.0, 3.1.0, 4.0.0,
  the pre-release 4.0.0 builds and the first 5.0.0 test build, on Season 13 (`579987ED`,
  `538A77B7`) and Season 14 (open beta, launch, hotfix). Also checked: refusing a
  simulated future season, a Season 14 build without PD2's category check, a D2Client
  whose stash draw differs, and a backup from another season. An independent
  disassembler check confirms the hooks and code on each build, and that the tab
  variable is the one PD2 highlights its Stash category from.
- The injected code was run in a CPU emulator on every build, at its usual address and
  relocated. Buttons are redrawn only with the stash open on tabs 0–9. On a category,
  clicks skip PlugY and return what D2 alone would. D2's own stash-draw instructions,
  run with the draw hook in place, reach PlugY's button draw only on tabs 0–9 and
  otherwise end exactly as D2's would. Registers and stack are preserved.
- In game, the first 5.0.0 test build (clicks and the redraw only) still showed the top
  of PlugY's buttons above PD2's frame on Gems; the draw hook is the fix for that.
- **Tested in game** on the Season 14 hotfix: no PlugY buttons on Gems, Runes and the
  other categories, and they still show and work on the Stash category.

## 4.0.0 — 2026-10-27

Major version: what's written into `ProjectDiablo.dll` on Season 14 changed. Season 13
output is byte-identical to 3.1.0–3.2.1.

### Added
- **Season 14 support.** Stat ranges with PlugY's stash pages on Season 14. Tested in
  game on the Season 14 hotfix build: ranges show, pages go both ways, one tooltip.
  - Season 14's hook table has 65 entries. The first 14 are the same as Season 13's,
    then come 21 new hooks (PD2's rewrite of the party portraits), then the panel
    hook at entry 35. The patch moves the panel record up and ends the table there,
    so PD2 installs only hooks that were tested with PlugY.
  - **PD2's entry 13 is left out on Season 14.** It hooks the same D2Client call as
    PlugY (`0x4437C`, PlugY's `/players` default). On Season 13, D2Win loaded
    `ProjectDiablo.dll` itself; on Season 14 it doesn't, so PD2 now installs after
    PlugY and wins that call. Its Season 14 version wraps the UI draw with the new
    stash's logic, and with it every PlugY stash page button went to the next page.
  - **No more second tooltip on Season 14.** D2's own panel draw (which the patch
    runs so PlugY's pages appear) printed D2's plain tooltip next to PD2's augmented
    one; on Season 13 they line up, on Season 14 they don't. On Season 14 the panel
    code now moves D2's mouse position off-screen during that draw and puts it back
    before PD2's renderer. The mouse variables are read from the panel draw's own
    code, not hard-coded.
- Only the first 14 hooks of a known season are accepted. A build whose hooks differ
  gets *this version of PD2 isn't supported yet* and nothing is written.

### Fixed
- **PD2's module table is now found inside the hook installer.** On Season 14 the
  first match for its pattern in the file points somewhere else, so any 3.x patch on
  Season 14 read the wrong table and couldn't have worked.
- A Season 14 DLL patched by 3.x is upgraded automatically from the backup.
- The code-cave packer skips caves too small for the next instruction, and the cave
  size follows the longest instruction.

### Changed
- README: Season 14 setup now includes the patch; the "Which season?" table and
  troubleshooting are updated.
- Launcher reports 4.0.0 too (no functional change).

### Checked
- 55 offline checks across Season 13 (`579987ED`, `538A77B7`) and Season 14 (open
  beta, launch, hotfix): fresh patch, re-run, restore, upgrades from 2.2.0, 3.1.0 and
  the pre-release 4.0.0 builds, a simulated future season, and Restore refusing a
  backup from another season. An independent disassembler check confirms the hooks
  PD2 will install and the injected code on each build.
- The Season 13 rollback zip on the mirror was re-uploaded on 22 Oct: same game files,
  minus five settings files, so extracting it no longer resets your settings.

## 3.2.1 — 2026-10-24

Season 14 is live. Fixes for people whose game the PD2 launcher just updated.

### Fixed
- **An S14 DLL patched by an older version was reported as unpatched.** Versions
  before 3.2.0 didn't check the season, and the v3.1.0 README said to re-run
  `Run-Patch.bat` after every update, so some Season 14 DLLs got patched. Season 14
  has a second match for the `-plugy` gate pattern. Once the real gate was patched,
  3.2.0 found the other one and said *isn't supported yet ... Nothing was changed*
  (with "entry -1"), without mentioning the DLL was already patched. The gate is now
  the match whose table holds the panel hook entry. On such a DLL the patcher says
  *PATCHED BY AN OLDER VERSION - NOT SUPPORTED* and points to `Restore-Original.bat`.
- **The season check now runs before "already patched"**, so an old patch on an
  unsupported build is never reported as `ALREADY PATCHED`.
- **`Restore-Original.bat` could put a Season 13 DLL into a Season 14 game.** After
  an update, `ProjectDiablo.dll.stock-backup` is still the previous season's DLL, and
  the old restore copied it over blindly. It now restores only when the DLL is patched
  and the backup is from the same build. Otherwise it says *nothing to restore* or
  *from a different PD2 version*, and changes nothing.
- The *not supported* message no longer says "to keep using PlugY": PlugY doesn't
  need this patch, it's the stat ranges that do.

### Changed
- README: **Which season?** comparison, plus a Season 14 setup (PlugY without stat
  ranges, no testing modpack) next to the Season 13 rollback, and a section for
  people patched on Season 13 who've just been updated to Season 14.
- Launcher reports 3.2.1 too (no functional change).

### Checked
- Season 14 live (`ProjectDiablo.dll` 5,252,096 bytes) has the same hook table layout
  as the open beta: 65 entries, panel hook at 35. Refused, nothing written.
- `D2Client.dll` in Season 14 is byte-identical to Season 13's.
- Season 13: output byte-identical to 3.1.0 and 3.2.0 on both builds.

## 3.2.0 — 2026-10-21

Fixes found while checking a complete setup: PD2 rolled back to Season 13 with the
`s13p2m2` mirror, plus TDL's PlugY pack, plus this patch.

### Added
- **Asks for administrator rights when the game folder needs them** (e.g. under
  `Program Files`). `Run-Patch.bat` and `Restore-Original.bat` first check they can
  write to the folder. If they can't, they relaunch elevated: click *Yes* and the patch
  carries on in a new window. Click *No* and nothing is changed.
- **Stops on PD2 builds whose hook table is laid out differently from Season 13.**
  The Season 14 open beta still matches every signature, but adds 21 D2Client hooks
  ahead of the panel hook (entry 35 instead of 14). The patch switches off everything
  after the panel hook, so on Season 14 those new hooks would stay on alongside PlugY,
  untested. It now says *this version of PD2 isn't supported yet* and changes nothing.
- README: **Complete setup from scratch**: PD2, then the Season 13 rollback, then TDL's
  PlugY pack, then this patch, in that order, plus the two TDL tips that don't apply.

### Fixed
- **The window closed instantly on errors the scripts didn't expect**, such as
  *access denied* in a `Program Files` folder or the DLL being in use by another
  program. The raw PowerShell error flashed past unread. Both the patcher and the
  launcher now show `FAILED: <reason>` and wait for Enter.

### Checked
- The `s13p2m2` mirror's `ProjectDiablo.dll` is byte-identical to `538A77B7`, one of
  the two tested builds, and its `D2Client.dll` matches. Fresh patch, re-run, restore
  and upgrade from 2.2.0 all pass on it.
- TDL's zip doesn't overlap any file the mirror installs, and its `PlugY.ini` already
  has `Param=-3dfx -plugy`.
- No change to what's written into `ProjectDiablo.dll`. The output is byte-identical to
  3.1.0's on both Season 13 builds.

## 3.1.0 — 2026-10-21

Testing mode, for single-player packs such as
[TDLofCC/PD2-PlugY](https://github.com/TDLofCC/PD2-PlugY).

### Added
- **`Launch-PD2-PlugY (testing).bat`** — starts the game with `-direct -txt` so it
  loads the "testing" modpack's text files. Replaces the pack's `PlugY (testing)`
  shortcut, which runs `cmd /c start PlugY.exe -direct -txt` and so fails with
  *Read process memory failed* on current Windows 11 (`cmd.exe` is 64-bit).
- Launcher options **`-Testing`** and **`-GameArgs "<args>"`**, passed on to
  `PlugY.exe` and from there to the game; carried across the 32-bit hand-over.

### Fixed
- **README wrongly said shortcut arguments are ignored by `PlugY.exe`.** They aren't:
  it builds `Game.exe [-w] <its own arguments> <Param=>` (confirmed from its code).
- **README and patcher told everyone to use `Param=-plugy -3dfx -direct -txt`.**
  Only `-plugy` is needed. Forcing `-direct -txt` would make a testing pack's
  *normal* mode load the testing modpack.

### Checked
- TDL's `PlugY.dll` hooks the same D2Client offsets as the one this was developed
  with (including `0x99A56`, used by the stash-button fix). Static check only.
- No change to what's written into `ProjectDiablo.dll` (still the 3.0.0 code).

## 3.0.0 — 2026-10-21

Major version: the code written into `ProjectDiablo.dll` changed.

### Fixed
- **PlugY's stash page buttons are now visible.** They were hidden under PD2's
  top border because PD2's frame was drawn over them. The new panel code calls
  PlugY's button routine once more *after* PD2's renderer, only while the stash is
  open (checked via D2Client's UI state), so the buttons land on top. Tested:
  buttons visible and clickable, one click = one page, nothing drawn over the
  inventory or Horadric Cube, stat ranges unaffected.
- **Survives DLL relocation.** The old thunk used PD2's module table by absolute
  address, which would break if Windows loaded `ProjectDiablo.dll` elsewhere. The
  new code is position-independent (`call $+5 / pop`).

### Changed
- The injected code is now 57 bytes, packed into several small `int3` gaps and
  chained with jumps, instead of needing one 17-byte gap.
- **Automatic upgrade:** run on a DLL patched by 2.x, it re-patches from
  `ProjectDiablo.dll.stock-backup`, so updating is just running `Run-Patch.bat`.
- Signature search is much faster (`[Array]::IndexOf` anchoring).
- Launcher reports 3.0.0 too (no functional change).

## 2.2.0 — 2026-10-21

### Added
- **`Launch-PD2-PlugY.bat` / `.ps1`** — starts the game and fixes
  `PlugY: Read process memory failed.`, which suddenly stopped the game launching.
  `PlugY.exe` now fails almost every time it's started by a 64-bit program (Explorer,
  shortcuts, normal PowerShell) and works when started by a 32-bit one. The launcher
  runs through 32-bit PowerShell — and relaunches itself that way if started from
  64-bit — retries if PlugY still fails, cleans up the stuck `Game.exe` a failed
  attempt leaves behind, and shows any *other* PlugY error instead of hiding it.
  Measured: 12/12 launches failed from 64-bit parents, 5/5 worked from 32-bit.

### Changed
- README: launch with the launcher instead of `PlugY.exe`; new troubleshooting entry;
  hidden stash page buttons listed under known quirks.

### Investigated, not changed
- Moving PlugY's stash page buttons out from under PD2's top border via `PlugY.ini`
  doesn't work: PD2's frame paints the whole panel and the margin beside it.
  Fixing it needs PlugY's buttons drawn after PD2's frame, i.e. a DLL change.

## 2.1.0 — 2026-10-11

Usability fixes from the first round of friends trying it.

### Fixed
- **Window closed instantly** when run with right-click → *Run with PowerShell*,
  hiding every message. An error such as "Diablo II is running" flashed past unread,
  so it looked like nothing happened. The window now always waits for Enter.
- **False failure on re-run.** Running the script on an already-patched DLL
  reported `FAILED: signature 1 not found - PD2 changed too much` instead of
  `ALREADY PATCHED`. The gate signature required the unpatched bytes `75 ??` and
  never matched the patched `90 90`. Both are now recognised.
- **Output changed between runs.** On a re-run the code-cave search skipped the cave
  the thunk already occupied and reported a different address. Already-patched
  detection now happens first, before anything else is searched.

### Added
- `Run-Patch.bat` and `Restore-Original.bat` — double-click launchers that run with
  `-ExecutionPolicy Bypass`, so no PowerShell knowledge is needed.
- Verification after writing: the DLL is re-read and every change checked. If
  anything doesn't match, the backup is restored automatically.
- Version number shown in the banner.
- `-NoPause` switch for scripted/unattended runs.

### Changed
- "Diablo II is running" is now a large, unmissable message.
- README rewritten for the signature-based approach, with a troubleshooting section.

## 2.0.0 — 2026-08-06

### Changed
- **No longer locked to one PD2 build.** Every address is located by byte signature
  at run time instead of fixed offsets, so the patch survives PD2 updates. Re-run it
  after an update — no new version needed.
- The D2Client panel-draw address is decoded from `D2Client.dll` rather than assumed.
- Removed the SHA256 check that made 1.0.0 refuse any other build.

Tested on PD2 builds `579987ED…` (4,313,088 bytes) and `538A77B7…` (4,312,576 bytes).

## 1.0.0 — 2026-08-06

- First release. Restores BH item stat ranges under PlugY while keeping PlugY's stash,
  by installing PD2's hook table under `-plugy` and routing the panel hook through a
  thunk that runs both renderers.
- Hard-coded offsets, locked to `ProjectDiablo.dll` SHA256 `579987ED…`
  (Season 13 "Betrayal"). Refused to run on any other build, so it broke on the first
  PD2 update.
