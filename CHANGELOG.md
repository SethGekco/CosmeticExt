# Changelog — CosmeticExt

> Convention: **every change gets an entry here, in the same commit.** Several
> sessions work across this project and its siblings without seeing each
> other's context, so this file is the shared channel. Newest first, and always
> say *why*: the reason is what saves the next agent.

## [unreleased] — 2026-12-04

### Planned — Rex's visual ideas, as TODO #3
- Rex asked for TechnoType transparency, a hologram warp for SHPs and
  voxels, Tesla bolt variables and transparency, new laser and trail
  drawers, and AlphaImages that are animated and coloured, drift across the
  map or stay on the screen. He also wants the AlphaImage lag found and
  fixed. His words are in TODO #3 verbatim.
- The notes record what Phobos Development Build #48 already offers, so we
  don't duplicate it. They also record the Tesla formula as read from the
  `0x4C1F20` decompile. It is mostly a random midpoint split, with one sine
  term on `EBolt::Random`. Six decisions are open for Rex. Nothing is built.
- Rex kept the CIV1 test line in rulesmd.ini ("Keep for now").
- Rex then sent an explanation of how AlphaImage lights an area and why
  heavy use lags. It's in TODO #3, quoted. The decompile confirms the first
  half: a 0-255 light buffer at `0x87E8A4`, combined through a 256 x 256
  table at `0x88A118`. The re-shade from the terrain palette is not traced
  yet.

## [unreleased] — 2026-11-07

### Removed — the confirmed ColorRules test lines from the live rulesmd.ini
- Rex confirmed all four cases again on 11-07 and asked: "Please remove
  all confirmed working tags." His list: the free CMIN cyan, the AMCV
  starting red and cycling on deploy, war-factory yellow, the paradrop
  palette, then "IF intentional, remove all of these." All four are
  intended.
  - His MCV order this time, red, yellow, cyan, comes from the cycle it
    shares with his refineries' free miners: each miner takes the next
    colour too.
  - The live log's seven same-frame LightBlue free miners came from seven
    different AI houses (houses 2-7 are all Americans), each on step two of
    its own cycle.
- Removed with `tools/colorrules_test.py remove --keep CIV1,Color_Cycle01`.
  The lines were the AMCV, GAREFN, GAWEAP and AmericanParaDropSpecial ones,
  plus `[Color_Factory]` and `[Color_DropTest]`. Backup:
  `rulesmd.ini.bak-cosmeticext-20261107-191937`.
- Kept: `[CIV1] ColorRules=Color_Cycle01` and `[Color_Cycle01]`. Map
  civilians are the one case not yet seen in game, and Rex's request was
  for confirmed tags only. A plain `remove` takes them out.
- `--keep` is new. It makes a partial remove possible, so an unseen case
  can stay. It refuses a kept line whose rule section would go, a name the
  snippet never added, and a keep list that leaves nothing to remove.
  Tested on copies of the live file: a partial remove followed by a plain
  remove gives the same bytes as a plain remove alone.

## [unreleased] — 2026-11-01

### Seen in game — war factory, free miner, attachments and paradrop
- Rex's 11-01 game (still running when checked), his words: "GAREFN free
  CMIN comes out light blue (cyan). The vehicles all built from GAWEAP are
  yellow. Paradrop still has infantry in new palette. MCV started red,
  deploying and undeploying causes colors to shift in the order of Red,
  Cyan, Yellow, Red... repeat."
- debug.log agrees on every point:
  - `(factory) -> colour Yellow` for CMIN, MTNK, TNKD, FV, SCHP and ROBO,
    with each attached USAGUN Yellow too, so the aa65ffc factory and
    attachment fixes work;
  - two free CMINs, both LightBlue with LightBlue guns. FreeUnitExt shows
    one went to Americans and one to Netherlands, so each player's cycle is
    separate, and each player's MCV had already taken DarkRed;
  - 20 `E1 (superweapon drop) -> colour DarkBlue, palette iso`: the
    invoker's colour on the terrain palette;
  - the MCV shares Color_Cycle01 with the free miner, so after the miner
    took LightBlue, Rex's packed-up MCVs came out Yellow, then DarkRed.
- Still unseen: map civilians (`CIV1`, not on this map) and the save/load
  lines. The test snippet stays installed until Rex asks for it to go.

## [unreleased] — 2026-10-31

### Seen in game — deploying and packing up follow the cycle
- Rex's second 10-31 game (20:15), his words: "When I start with the MCV,
  it's red. When I deploy, I have a blue construction yard like my player
  color. When I undeploy it, I got light blue (or cyan). Deployed again, got
  blue, un deploy and got yellow."
- debug.log agrees: `AMCV #1047762 (deploy) -> colour LightBlue` and
  `AMCV #1047770 (deploy) -> colour Yellow`, each with its `drawing` line.
  GACNST has no rule, so the yard was never logged and wore the house
  colour.
- This is the default Rex chose (TODO #1, deploying): no rule passes along a
  deploy, so each packed-up MCV is a new AMCV on its own type's cycle and
  takes the next colour. Keeping the colour is the opt-in
  `Deploy.ColorRules.Inherit=yes`, which the test snippet doesn't set.

### Seen in game — the ColorRules MCV colour
- Rex's 10-31 game (19:43, the aa65ffc DLL `67d2d23a…`), his words: "the
  MCV indeed start red and deployed to my player color." debug.log agrees:
  both starting AMCVs got DarkRed (each house starts at the cycle's first
  colour), `drawing AMCV #1047699 in colour DarkRed`, and the yard has no
  rule, so it takes the house colour.
- Still not seen: war-factory yellow, the miner cycle with matching guns,
  and the paradrop palette. That game built only a power plant, barracks
  and engineers before it closed, so it had nothing to show for them. The
  log's six `kick-out … factory product` lines show the factory hook now
  runs.

## [unreleased] — 2026-10-30

### Deployed — the ColorRules fix build (aa65ffc)
- The CI artifact of aa65ffc (run 41175384258: build and tests green, 0
  warnings) is now the live `CosmeticExt.dll`, sha256 `67d2d23a…`. Its
  `.syhks00` lists all 23 hooks, the four new ones included. The game
  wasn't running.
- Backup of the previous DLL (0690f1c, `c21006c3…`):
  `CosmeticExt.dll.bak-cosmeticext-20261030-231108`.
- The test snippet stays installed in rulesmd.ini, unchanged.
- Not seen in game yet. What Rex should see is in docs/colorrules.md,
  "What to look for".

### Fixed — ColorRules faults from Rex's first game
- Rex played Blockade with the test snippet (22:32). His words: "Paradrop
  definitely changes the pallet, I didn't see my color be initially dark
  red for anything. I had units built from the allied warfactory, they
  weren't yellow." His debug.log had no `(factory)` line at all, and CMIN's
  attached USAGUN logged as a second `(free unit)`.
- **`Factory.ColorRules` never fired.** The product test was
  `building->Factory->Object == object`. Sidebar production lives on the
  house (`HouseClass::Begin_Production`, `0x4FA4F5`), which never sets
  `BuildingClass::Factory`, so no unit a human built ever matched. Now any
  factory in `FactoryClass::Array` whose `Object` is the unit counts. Why
  it matters beyond this DLL: CloningExt's `.construct` profile uses the
  same test (see the encyclopedia note).
- **Attachments were taken for free units.** TechnoAttachmentExt unlimbos
  an object's attachments inside the object's own `Unlimbo`, so CMIN's
  USAGUN was born inside the refinery's Grand_Opening window and took a
  step of its cycle. New hooks at `Unlimbo`'s two success exits
  (`0x6F6D0E`, `0x6F6F20`) bracket "still entering the map". Whatever is
  born in that span is part of the parent: it ignores factory, free-unit
  and superweapon rules, takes no cycle step, and wears the parent's look
  unless its own type has `ColorRules=`. Logged as `(attached)`.
- **Phobos' direct calls skipped the colour.** Phobos calls
  `GetRemapColour` (`0x705D70`) directly, not through the vtable, in its
  SHP-vehicle blitter fix and two other places, so the vtable wrap missed
  the Terror Drone, Squid and Dolphin. The wrap is gone. Two hooks at the
  function's art-palette and house-colour exits (`0x705D92`, `0x705DE9`)
  hand its own tail our scheme instead. Nobody else hooks either address.
  `ColorRules.h` and the DllMain call went with the wrap.
- **Rex's "no dark red" is most likely not a draw fault.** The paradrop's
  palette came through the same path, and the voxel blits call the same
  function. The only units meant to show a colour were his MCV, which he
  deployed at once, and his first miner, LightBlue beside his DarkBlue.
  To settle it, the first 20 objects drawn in a stored look are now logged
  (`drawing AMCV #… in colour DarkRed`), and so are the first 6 kick-outs
  of each game, whatever they turn out to be.
- Not yet seen in game. `check_hook_bounds --exe` and `check_hook_overlap`
  are clean with the four new hooks.

### Deployed — the ColorRules test snippet
- Rex asked for it on 2026-10-30. The new `tools/colorrules_test.py install`
  put the docs/colorrules.md snippet into the live game's rulesmd.ini:
  - five lines in `[CIV1]`, `[AMCV]`, `[GAWEAP]`, `[GAREFN]` and
    `[AmericanParaDropSpecial]`;
  - the three `[Color_*]` sections above the file's EOF-guard comment.
- 17 lines added, none changed. Backup:
  `rulesmd.ini.bak-cosmeticext-20261030-222940`. Nothing had the file open,
  and the game wasn't running.
- To undo it, run `tools/colorrules_test.py remove`, not the backup. Why: the
  Zoo Tycoon session also edits rulesmd.ini (`[#include]`), and restoring the
  backup would undo its changes. `remove` deletes only the marked lines; a
  round trip on a copy came back byte-identical. The script reads the
  snippet from the doc, so the two can't drift apart.
- Not seen in game yet.

### Checked — loading a save made before `ColorRules=`
- The save stream's `Read` (`0x4A2B60`) returns `E_FAIL` with nothing read,
  and no exception, when it runs out of blocks. So with the new DLL, a save
  from before this feature fails the 4-byte magic read cleanly and loads
  with vanilla colours. Why: Rex's existing saves go through that path
  first, and a throw there would have broken them. Disassembly only;
  recorded in DESIGN.md.

### Deployed — `ColorRules=` first build
- CI run 41171835314 (commit 0690f1c; build and test green, 0 warnings)
  produced `CosmeticExt.dll` with sha256 `c21006c3…`. It was copied
  byte-identical into the live game dir, replacing `0c81c55a…`. Backups:
  `CosmeticExt.dll.bak-cosmeticext-20261030-221759` and the matching `.map`.
- Its `.syhks00` lists 19 hooks: the 13 ColorRules seats in DESIGN.md, the
  five sound hooks, and the toolchain's `0x7504C9`. It imports only
  KERNEL32. It is still last in both `wine-game.sh` and
  `ClientDefinitions.ini`. Not yet seen running. Rex has the test snippet
  in docs/colorrules.md; his INIs were not touched.
- Comments and docs now credit Antares, not Ares, for clearing `IsReady`
  only after a real launch. Why: that was read in Antares-src, and classic
  Ares was not checked.

### Added — `ColorRules=` docs and test snippet; build warning fixed
- `docs/colorrules.md`: the tag reference, when a look is decided and which
  rule wins, every *Reading* and *Builder's choice*, the limits, and a test
  snippet that uses only sections and colours present in Rex's loaded mod.
  DESIGN.md gains the engine's remap path, the design decisions and the
  hook table. README and TODO #1 point at them.
- README: CosmeticExt must now stay **last** in the `-i=` list. Why: its
  savegame block is the last thing in the file, which is what lets a save
  made without it load.
- Fixed MSVC C4456 (a shadowed iterator in `OnUnlimbo`), the build's only
  warning. The "palette has no remap" warning no longer builds a string
  every frame.

### Added — `ColorRules=` engine side, first build (TODO.md #1)
- `src/Color/ColorModel.*`: the cycle (`Increment`/`Decrement`/`Random` as a
  shuffle, every `Repeat=` restart point, House/Game/Source scope) and the
  per-channel precedence. Pure C++, 348 host checks in
  `tests/test_color_model.cpp`. Why: the rules are the easy part to get
  wrong and the only part that can be tested without the game.
- `src/Color/ColorRules.cpp`: the INI tables, the per-object look kept by
  UniqueID, the creation contexts (factory, cloning vat, free unit,
  superweapon, paradrop, Ares UnitDelivery, deploy/undeploy), and a
  savegame block at the very end of the save, so a save made without it
  still loads. The draw side wraps `GetRemapColour` in the four techno
  vtables (slot 0x1E4) from DllMain: no stolen bytes, and Phobos' hook
  inside the function keeps working.
- Why this design: presentation only (owner, losses and AI never change),
  and deterministic online (the look is decided at sim events in creation
  order, "random" is hashed, the synced randomizer is never touched).
- Not yet seen in game. Docs and the test snippet follow.

### Decided — the colour cycle's default scope (TODO.md #1)
- Rex chose on 2026-10-30: by default each player keeps their own place in a
  colour cycle, and each starts at the first colour. Game-wide and
  per-source cycles stay available as settings.
- Every `ColorRules=` decision is now answered. Why: the spec can be built
  without guessing. Nothing is built yet.

### Decided — `ColorRules=` overlaps and owner changes (TODO.md #1)
- Rex answered the three overlap examples on 2026-10-30: by default a rule
  never passes along a chain.
  - A delivered refinery's free harvester follows the refinery's
    `FreeUnit.ColorRules`, not the superweapon's.
  - A clone doesn't get the barracks' `Factory.ColorRules`.
  - A deployed yard uses its own type's rule.
- Each case gets its own opt-in tag to carry the colour over instead. The
  names in TODO.md are suggestions only.
- By default a rule stays when the owner changes.
- Only the cycle's default scope is still open. Rex asked what the earlier
  reading meant, so it was explained with an example. Why: so the builder
  has every default before writing any code. Nothing is built yet.

### Decided — five of the six `ColorRules=` questions (TODO.md #1)
- Rex answered on 2026-10-30. His words are quoted verbatim in TODO.md, each
  followed by what the builder takes from it:
  - the cycle scope is an INI setting, and by default one sequence runs for
    the whole game;
  - `Repeat=` names where the cycle restarts;
  - remap and palette rules both apply, with a toggle to make one replace;
  - `Invoker` falls back to the neutral (civilian) colour;
  - remap still applies on a switched palette when it can.
- Still open: what happens when two rules reach one object along a chain (a
  delivered refinery's free harvester, clones, an MCV deploying), and whether
  a rule survives an owner change. TODO.md has an example of each and the
  recommendation sent to Rex. Why: Rex asked for examples before deciding.
  Nothing is built yet.

### Deployed — LOCAL fix and `[SoundList]` diagnostic
- CI run 41159376142 (commit fadc0fb; build and test green, 0 warnings)
  produced `CosmeticExt.dll` with sha256 `0c81c55a…`. It was copied
  byte-identical into the live game dir, replacing `e93526f2…`. Backups:
  `CosmeticExt.dll.bak-cosmeticext-20261030-192016` and the matching `.map`.
- Same six hooks at the same seats and sizes as before. It imports only
  KERNEL32. Registration is unchanged: it is already in both `wine-game.sh`
  and `ClientDefinitions.ini`. Not yet seen running.

### Verified in game — the Explosion14 listening test
- Two games on 2026-10-26 (00:17 and 00:29) ran with the listening test
  installed. debug.log listed Explosion14 and `Explosion14_D1..D3`, with
  `bandOf=` and the inherited model, and logged 20 runtime decisions. All of
  them match the design:
  - the bands switch past 4, 14 and 32 cells (12.6 → D1, 14.1 → D2,
    46.7 → D3);
  - the delay is 0.25 frames per cell, rounded and capped at 15 (22 cells →
    6 frames, 56.2 → 14);
  - the echo happens only from 14 cells (12.5 → none, 14.1 → one).
  So the PlayAt hook's band rewrite and deferral run in game. Volume, pan and
  the echo's actual playback are not logged; Rex's ears are the check there.
- **One sound short.** The engine reported 820 sounds. The installed
  soundmd.ini has 850 `[SoundList]` keys and 821 distinct names, and all
  three variants are among the 820, so one other sound is missing. The same
  count against the vanilla soundmd matched exactly (818). Offline checks
  ruled out duplicate keys, key and section CRC clashes, non-numeric keys,
  names over 31 characters and missing samples. Hence the new diagnostic
  below.
- Games launched from 2026-10-26 19:31 on had no Ext DLL injected at all.
  syringe.log recognised only Antares, CnCNet-Spawner, PhobosCompatExt and
  Phobos (2,973 hooks), so those logs say nothing about CosmeticExt. This is
  not a CosmeticExt fault: every sibling DLL was missing in the same way.

### Added — `[SoundList]` loss diagnostic
- At load, every distinct `[SoundList]` name is checked against the engine's
  sound list, the same way `LoadAll` and `FindIndex` compare names. Any name
  that did not become a sound is logged as
  `[CosmeticExt] [SoundList] <key>=<name> did not become a sound.`
  A totals line follows whenever names and sounds differ. So the next game
  names the sound missing from the 820, or shows that the engine's INI saw
  fewer keys than the file has.

### Fixed — `Type=LOCAL` sounds use the engine's distance
- The band pick, the travel delay and the echo threshold now measure a LOCAL
  sound from the screen centre, as the engine's volume function does
  (`test bl,0x40` at 0x750BFA). They used to measure every sound beyond the
  screen edge, so a LOCAL sound with `Distance.Bands` would have switched band
  at a different distance from the one it fades by. Vanilla has 31 LOCAL
  sounds (ambients and loops). The volume and pan hooks were already right,
  since they read the engine's own locals.
- The maths moved into `DistanceModel::ViewDistance`, with 14 new host checks
  for both metrics (74 in all). `ReadINI` now warns when only one of a sound
  and its band is LOCAL, and the per-sound debug.log line marks LOCAL sounds.
  Explosion14 is not LOCAL, so the installed listening test plays the same.

### Added — project
- `TODO.md`, starting with Rex's request for `ColorRules=` (verbatim):
  - remap-colour cycles, `Owner` and `Invoker` remaps, and `PaletteSwitch`;
  - set per TechnoType, superweapon (UnitDelivery, ParaDrop), factory and
    `FreeUnit`;
  - with civilian/neutral units as the key case.
- The notes there give the engine fields, the Antares prior art (anim
  `LightConvert` re-owning) and the open decisions. They decide nothing that
  Rex hasn't. It belongs in CosmeticExt because it changes colours only: the
  zombie example keeps `civilian` as the owner.

## [unreleased] — 2026-10-25

### Deployed — Explosion14 listening test
- Installed loose in the live game dir, with no file there replaced:
  `soundmd.ini` (sha256 `f4bfb36c…`), `audio97.idx` (`6a943ef0…`) and
  `audio97.bag` (`5e2e183d…`, 12 PCM samples, 0.7 MiB).
- The soundmd is the one the game was reading: vanilla `ra2md.mix/localmd.mix`,
  818 sounds, matching the logged count. It is not the mod folder's 871-sound
  soundmd.ini. Changes:
  - `[CosmeticExt] LogBudget=200`;
  - Explosion14 (the tank-shot impact, `Report` of S_CLSN58) gets Scatter 2,
    Diffuse 0.5, Delay 0.25, Echo 1 from 14 cells;
  - the baker's bands `Explosion14_D1..D3`, from 4, 14 and 32 cells, and
    `Distance.Falloff=inverse`.
- Every non-blank vanilla line was checked as kept, in order. `[SoundList]`
  has 821 unique names and no duplicate keys, and all 12 variant samples are
  present in the bag. The vanilla copy is saved beside it as
  `soundmd.ini.vanilla.bak-cosmeticext-20261025-225445`.
- To revert, delete the three files. The original never left its MIX.

### Found — `Type` bits in the volume function
- `0x800` returns silence for sources in unrevealed cells. `0x40` (`Local`)
  measures from the screen centre instead of beyond the edge. `Screen` is
  never tested. The DLL's `EdgeDistance` ignores `Local`, so a LOCAL sound's
  band, delay and echo distance would disagree with its fade. Explosion14 is
  not LOCAL. The fix is still open (DESIGN.md, "Known gap").

### Fixed — baker levels
- Far variants were too loud, then turned down as a whole. The ground comb and
  the scattered tail were energy-normalised against white noise. An explosion
  is mostly bass, where the comb adds in phase and the air-absorbed tail
  concentrates, so on vanilla `gexp14` the far bands came out up to 2.9× the
  energy air absorption leaves. The clip guard then scaled whole variants down
  1.5–9.3 dB, giving an audible level step at every band edge. It was found on
  the first Explosion14 listening-test bake, before anything was installed.
- Now each variant keeps exactly the energy air alone leaves of its own sample,
  and full scale is kept by a look-ahead peak limiter (`limit_peaks`, about
  1.5 ms around each peak) instead of whole-variant scaling. Measured on
  `gexp14a`–`d` and `snukexpl`: level within 0.16 dB of air-only, deepest
  limiter cut 1.9 dB. The bake report now notes cuts deeper than 3 dB.
- Two tests added: a bass-heavy sound's energy must equal air-only within 1%
  (the old code gave 1.74×), and the limiter must leave the body untouched,
  including peaks at the very first and last frame.

### Verified in game
- **VERIFIED, 2026-10-25, first launch through the CnCNet client.** In
  syringe.log CosmeticExt is recognised and its handshake answers 0. The
  hook count went from 3547 to 3553, i.e. our five plus the inherited
  0x7504C9. debug.log shows `[CosmeticExt] loaded (built Oct 26 2026
  04:40:14)` (the deployed CI build) and `soundmd.ini: 818 sound(s), 0 with
  distance behaviour`. That proves the LoadAll-exit hook fires and the
  handle-dereferencing sound walk reads the loaded mod's sounds. The game
  ran 32 minutes and Syringe exited with code 0. Its only exception was the
  same first-chance C++ one (0xE06D7363) that runs without CosmeticExt also
  log.
- Not yet exercised: the distance behaviour itself. No sound in the mod's
  soundmd.ini uses the tags, so the PlayAt, volume and pan hooks ran their
  inactive paths only.

### Deployed
- CI run 40270184852 (commit 1f300cf, 0 warnings) produced `CosmeticExt.dll`
  with sha256 `e93526f2…11aec72`. It was copied byte-identical into the live
  game dir, with no earlier copy there. `-i=CosmeticExt.dll` was appended after
  WarZoneExt in both `Resources/Compatibility/Unix/wine-game.sh` and
  `Resources/ClientDefinitions.ini`; backups are `*.bak-cosmeticext-20261025-214212`.
  It imports only KERNEL32, like WeatherExt. It has not yet been seen running:
  the game that was open at deploy time was launched before it was registered.
- Documented in DESIGN.md: the DLL also installs Phobos `Debug.cpp`'s
  `0x7504C9` hook and its four byte patches, as every sibling Ext DLL does.
  This is harmless (log-only and identical bytes), but the overlap checker
  cannot see it.

### Changed — build
- Silenced the one MSVC warning (C4996, `TacticalClass::CoordsToClient`
  deprecated) at its single call, with the reason in the code. YRpp prefers an
  inline twin that measures against different view bounds (0xB0CE28), but
  the engine's own volume function calls 0x6D2140 (at 0x750BB9). Switching
  would make the band distance disagree with the distance the engine
  attenuates by.

### Added — distance-dependent sound (soundmd.ini)
- `Distance.Bands=` / `Distance.Bands.From=`: play a different sound by
  distance. This was the first ask: a close, a nearby-off-screen and a far
  version of an explosion. The pick is made at `PlayAt` (hook 0x7509E0), by
  rewriting the sound index before vanilla reads it. Bands inherit their
  base's `Distance.*` tags, so a far variant falls off like its base unless it
  says otherwise.
- `Distance.Falloff=inverse` with `Distance.Rolloff` / `Reference` / `Fade`:
  spherical spreading (−6.02 dB per doubling) in place of vanilla's linear fade
  to `Range`. `Range` stays the audibility limit, eased out over `Fade`, so no
  sound starts reaching further than its author allowed.
- `Distance.Scatter=` (random ±dB growing with distance) and `Distance.Diffuse=`
  (stereo collapse toward centre): atmospheric scattering, the only parts of it
  a volume and pan can express. Scatter for controller-held sounds is a hash of
  (controller, sound), because 0x750D40 re-levels those every frame and a fresh
  draw would flutter.
- `Distance.Delay=` / `Delay.Max` and `Distance.Echo=` / `Echo.Delay` /
  `Echo.Volume` / `Echo.From` / `Echo.Sound`: travel time and multipath
  repeats, through a frame-driven queue (main-loop hook 0x55D3DA). Only
  non-looping sounds with an idle or absent controller are deferred: a loop
  played free would never stop, and a busy controller means vanilla wants to
  keep or replace what it plays.
- `[CosmeticExt]` in soundmd.ini: `Enabled`, `LogBudget`, `QueueMax`, and any
  `Distance.*` key as a default for every sound. Precedence: own > band base >
  `[CosmeticExt]` > vanilla.
- Everything uses the engine's own distance unit (Chebyshev pixels beyond the
  view edge, vertical doubled, ÷ 60), so `Range=` and the new tags mean the
  same thing. All of it is multiplayer-neutral: audio draws only from the
  unsynced randomizer.

### Added — `tools/distance_bake.py`
- Bakes the frequency side of distance, which the engine's mixer cannot do live
  (a volume and a pan per channel, no filter, no send): ISO 9613-1 air
  absorption, a ground-reflection comb, and a scattered tail. It writes an
  `audioNN.bag/.idx` that Antares loads on top of `audio.bag`, plus a
  soundmd.ini copy with the variant sections and `Distance.Bands` filled in.
- Air is applied over the path **beyond** the on-screen distance only, since
  the vanilla sample already is the on-screen sound. The first draft applied it
  over the full distance and double-counted.
- PCM16 output by default. IMA ADPCM's noise refilled band 3's top octave
  (−56 → −20 dB on vanilla `gexp14a`) and undid the muffling.
- Stereo IMA ADPCM in YR's bag is byte-interleaved L/R, not the MS-IMA
  4-byte-group layout. That was measured on all five vanilla stereo ADPCM
  samples (2–3× smoother); the decoder/encoder use the measured layout.
- It is idempotent (`;cebake` markers), reuses renders across repeated or
  shared samples, and refuses to overwrite an `audioNN` it did not write.

### Added — project
- Repo scaffold from WeatherExt: YRpp 3ba9495 / Phobos 4747562, MSVC v142 CI
  with the hook-overlap and hook-bounds checks against the YR Hook
  Encyclopedia registry, plus a Linux job running the host tests.
- `tools/mixread.py`, vendored verbatim from MapForge commit 647c8ac (header
  line only).
- Host tests: `tests/run_tests.sh`, with 60 C++ checks (74 since the LOCAL fix) of the distance model
  and 21 Python tests of the baker (23 since the level fix).
