# CosmeticExt — TODO

Newest request first. Each item keeps Rex's words verbatim, followed by notes
for whoever builds it. The notes are leads and open questions. They decide
nothing that Rex hasn't.

---

## 3. Transparency, hologram warp, Tesla, laser and trail drawers, animated colour AlphaImages — not started, decisions open

Requested 2026-12-04. Verbatim:

> New ideas:
>
> Control Transparency levels of technotypes
> Control graphical waviness; try to resemble hologram. In theory, we could control how images of both shps and voxels appear by disorting them. Not only could we make them wiggle in a weird way, we could possibly also shift them around line by line.
>
> customize tesla arcs variances, transparency, etc. Teslas has some type of formula, it would be nice to list all the variables to alter it (it's some type of sin math)
> customize laser beam behaviors; create new drawers
> line trails; new drawers (like pixelated spray paint tool), allow transparency and allow giving the drawers weight.
> AlphaImage is not a traditional animation, it's more of a light with an image. Typically, the image is not in color and is static. I would like to make it possible to make an alpha image animated and in color. In theory, these can be used to fabricate fog in the game (not to be confused with fog of war), forest fire smokes, radiation, etc.
>
> I would like to also have it so the player can have them travel across the world or stay attached to their screen. In theory, players could have a sense of being in a world with a lot of smoke. The screen is showing smoke that is transparent providing a slight fog. There can be smoke shifting in the world across the map, there can also be stuff attached to the user's screen. This will make the illusion the player is a camera looking around or something if the user likes.
> Heavy alpha image use produces lag though, that will need to be investigated and fixed

**What already exists.** The live Phobos is Development Build #48. The
vendored Phobos docs (2026-06-26) may list tags that build doesn't have, so
check each one in game before relying on it.
- *Translucency.* The engine blends SHPs only at 25, 50 or 75%. Phobos uses
  those same levels for `Translucency=` on animations, with keyframes. Phobos
  has no translucency tag for TechnoTypes. Any other level, such as 10% or
  60%, needs our own blending.
- *Tesla.* Phobos weapon tags: `Bolt.Disable1-3`, `Bolt.Arcs` (default 8),
  `Bolt.Duration` (1-31 frames, default 17), `Bolt.FollowFLH` and
  `EBoltZAdjust`. Its LaserTrails add `Bolt.Color1-3`.
- *Lasers and trails.* Vanilla has `LaserInnerColor`, `LaserOuterColor`,
  `LaserOuterSpread` and `LaserDuration`; Phobos adds `IsSingleColor`. Phobos
  LaserTrailTypes draw as `laser`, `ebolt` or `radbeam`, with `Color`,
  `Thickness`, `FadeDuration`, `SegmentLength`, `IsHouseColor`, `IsIntense`,
  `CloakVisible`, `Beam.Color` and `Beam.Amplitude`. There are no other
  drawers.
- *AlphaImage.* It is one static greyscale SHP frame
  (`ObjectTypeClass::AlphaImage`). An `AlphaShapeClass` (array `0x88A0F0`)
  holds `AttachedTo`, `Rect` and the image. It lights or darkens what is
  under it; it never draws a colour of its own. Phobos stopped Ares
  re-creating it every frame for buildings, and added
  `WarheadParticleAlphaImageIsLightFlash` and
  `LightFlashAlphaImageDetailLevel`.

**The Tesla formula.** Read from the Ghidra decompile of the bolt drawer
`0x4C1F20` (OpenYR/re/decomp); the builder should confirm it in a debugger.
- It is mostly not a sine. The drawer halves each segment while the segment
  is longer than 64 leptons, at most 8 levels deep. Each new midpoint moves
  by a random offset of about 23/256 (9%) of the bolt's length, and that
  offset halves at each level.
- While a segment is longer than 102/256 (40%) of the whole bolt, the side
  bolts branch from the main bolt's midpoint at half the offset. Below that,
  each bolt jitters on its own.
- The sine Rex remembers: at the first split, six values from
  sin(`EBolt::Random` × π / 7…12) bend the first midpoint. `Random` is
  0-255, chosen when the bolt fires, so each bolt bends differently.
- Each level draws three z-buffered lines: two in the weapon's colour and one
  in fixed palette colour 15. They are solid, with no transparency. A bolt
  lives 17 frames by default.
- So the knobs are: the split length (64), the depth (8), the offset (9%),
  the branch threshold (40%), the six sine divisors (7-12), the third line's
  colour, the line count and the lifetime. Transparency needs a new line
  drawer that blends.

**Engine notes for the builder**
- SHPs draw through the engine's blitters. A blitter of our own can offset
  each pixel row by a wave, or shift single rows (the hologram), and can
  blend at any level (transparency). Voxels draw into a cache surface first,
  then get blitted, so the same blitter can cover them.
- An animated, coloured AlphaImage is a new drawer, not a change to
  AlphaShapeClass: the engine's alpha pass only scales brightness.
- The lag: measure it first. Count the alpha images on screen against the
  frame time, then find which pass costs: the alpha pass, or the redraw of
  the area under each image. The PerfExt session knows the profiler.

**How AlphaImage works, from Rex (2026-12-04, quoted as he sent it):**

> "Yeah it works same as AlphaImage
> 0-255 scale
> Game keeps track of lighting per areas in a buffer
> And when you apply an alphaimage=
> Game copies that index value directly to buffer to adjust that area lighting
> The inefficiency of that is in how its done
> It takes lighting value and recomputes from terrain palette entry against a color table to produce the new color so from root itself all over again
> So heavy alphaimage use gets laggy"

What the decompile shows so far:
- The first half matches, with one detail. The light buffer is the 16-bit
  surface at `0x87E8A4`, which wraps like a ring buffer, and holds values of
  0-255.
- An alpha pixel isn't copied straight into it. The drawer sets
  `light = table[light + alpha * 256]`, from a 256 x 256 table at `0x88A118`
  that `0x420E90` builds.
- `0x420F40` does this for every alpha shape, and `0x421350` for one area.
  It skips screen cells marked `' '` in the 60-wide map at `0x7E2B20`. Both
  are called from the tactical code at `0x6D3660` and `0x6D71E0`.
- The second half, re-shading each pixel from its terrain palette entry
  through a colour table, isn't traced yet. Follow where the `0x87E8A4`
  values are read; 18 decompiled functions use that surface. That re-shade
  is the likely place to cut the cost, for example by re-shading only the
  pixels whose light value changed.

**Decisions open for Rex** (sent 2026-12-04)
1. Transparency: any level from 0 to 100%, or only 25/50/75? Does it change
   by state, such as cloaked, damaged or selected? For example,
   `[MTNK] Translucency=40`.
2. Hologram: which settings? For example, wave height in pixels, wave length
   in rows, speed, random row shifts (a glitch), dark scanlines and a tint.
   Does the shadow warp too?
3. Tesla: given the knobs above, which ones should be tags? Ours or Phobos'
   name where Phobos already has the tag (`Bolt.Arcs`)?
4. Laser and trail drawers: which drawers besides the spray paint? Does
   "weight" mean thickness, or that the trail sags, falls or drifts? Our own
   trail types in CosmeticExt, or new draw types inside Phobos'
   LaserTrailTypes (a change to Phobos)?
5. Animated colour AlphaImages: does the colour blend over the scene (like
   translucent smoke) or light it (like the current AlphaImage), or either,
   by a tag? Does world smoke drift with a wind direction and speed? Is
   screen-attached smoke set by the map, by rules, or by a player option?
6. Which idea first?

---

## 1. Remap-colour and palette overrides (`ColorRules=`) — built 2026-10-30, first game showed three faults (fixed; games 10-31 to 11-07 confirmed every case in the test snippet except map civilians, and save/load is unseen; test lines removed 11-07 except CIV1)

**Status (2026-10-30).** Built as specified below: `src/Color/`, host tests
in `tests/test_color_model.cpp`, reference and a test snippet in
[docs/colorrules.md](docs/colorrules.md), engine notes in DESIGN.md. The
docs list every *Reading* and *Builder's choice*. Left to do:

- First game (Rex, 2026-10-30, Blockade): "Paradrop definitely changes
  the pallet, I didn't see my color be initially dark red for anything. I
  had units built from the allied warfactory, they weren't yellow." Fixed
  since: factory products were never recognised (sidebar production leaves
  `BuildingClass::Factory` empty), CMIN's attached USAGUN counted as a
  second free unit, and Phobos' direct `GetRemapColour` calls skipped the
  vtable wrap (now hooks inside the function). See DESIGN.md, Status.
- Rex runs the test snippet again. Proof is war-factory units in yellow on
  screen, and `(factory)`, `(attached)` and `drawing ...` lines in debug.log.
- Check in game: a save and a load restore the colours (`saved ...` and
  `restored ...` lines); a paradrop plane keeps its own colour while its
  troops take the rule; a deployed MCV follows its own type's rule.
- Not covered, by choice, and listed in the docs: `PreClick`/`PostClick`
  UnitDelivery weapons, and `Factory.ColorRules` on a construction yard.


Requested 2026-10-30. Verbatim:

> The ability to override the recolorable parts of graphics with another.
> There's a special remap color that is typically the player's chosen color. I
> want the ability to override it via TechnoType entry. I would like a tag that
> also overrides it via UnitDelivery or Paradrop Superweapon types. Make sure
> especially, but not exclusively, it works for civilian/neutrals.
> Create a complicated setting that looks like the following:

```ini
[Color_Cycle01]
RemapColors=DarkRed,LightBlue,Yellow ;Entries under [Colors], accept new ones being added.
RemapColors.Pattern=Increment ;Decrement, Random
RemapColors.Repeat=Beginning;End,Random,Center,First,Last (First and Last is most useful for "Random" Pattern for it might not be the same as Beginning and End)

[Color_RemapOwner]
RemapColors=Owner;default

[Color_RemapInvoker]
RemapColors=Invoker;If a unit is spawned by a specific player, that player's remaps are used instead of who the unit belongs to.

[AMCV]
ColorRules=Color_Cycle01;from now on, it uses a color cycle

[AmericanParadropSpecial]
ColorRules=Color_Cycle01;While E1 doesn't have the tag, E1 instantiating from this superweapon do. If they did have a color rule, this overrides it if they conflict

[GAWEAP]
Factory.ColorRules=Color_Cycle01;while units might not have any color rules, or maybe they have a different one, this enforces a color rule on them and may override their existing one if they have one when built from this factory if they conflict

[GAREFN]
FreeUnit=CMIN
FreeUnit.ColorRules=Color_Cycle01;CMIN doesn't have any color rules, but this applies it simply for coming from this GAREFN's instantiation. 

[ZombieSpawn]
....
Deliver.Owner=civilian
Deliver.Types=ZOMBIE01
ColorRules=Color_RemapInvoker
;This superweapon spawns uncontrollable zombies that have a player's color for activating the superweapon. So while they have the player's color, they don't register as losses to their non-owner and they have no devoted loyalty to their non-owner in spite sharing their colors. 
```

```ini
~~~~~~~~~~~~~

[Color_PaletteDesert]
PaletteSwitch=desert01;desert01.pal is used instead of whatever the unit or building usually uses. Instead of a .PAL with a lot of blues and grays, it's a bunch of tans and browns.

;Artmd.ini
[ABRAMS]
Palette=abrams ;Ares allows users to define custom palette; this unit uses a palette called abrams.pal

;Rulesmd.ini

[AmericanParadropSpecial]
ParaDrop.Types=ABRAMS
ColorRules=Color_PaletteDesert;ABRAMS dropped by this superweapon appear like Desert Abrams instead of normal metallic variants.
```

### Notes for the builder (2026-10-30, from a quick source search only)

**Why it belongs here.** It changes colours and palettes and nothing else.
In the zombie example the owner stays `civilian`, so losses, loyalty and AI
are untouched. Keep it that way: the rule must never change `Owner`.

**Engine and prior art**
- A house's remap is `HouseClass::ColorSchemeIndex` → `ColorScheme::Array` →
  that scheme's `LightConvert`.
- Antares already re-colours one drawable this way: an anim's `LightConvert`
  is swapped for its new owner's scheme in `Antares-src/src/Ext/AnimType/Body.cpp:40`.
  That is the closest model for a per-object override.
- Neither Phobos nor Antares has a per-TechnoType remap or palette override;
  a grep found nothing.
- The instantiation paths to cover:
  - Ares UnitDelivery, which reads `Deliver.Types` and `Deliver.Owner` in
    `Antares-src/src/Misc/SWTypes/UnitDelivery.cpp:29-31`;
  - ParaDrop (`ParaDrop.Types` is read in `Ext/Side` and `Ext/HouseType`);
  - factory exit, for `Factory.ColorRules`;
  - the vanilla `FreeUnit=`, for `FreeUnit.ColorRules`;
  - the type's own tag.
- A quick grep didn't find where Antares reads the artmd `Palette=` that
  `[ABRAMS]` uses. Find it before writing `PaletteSwitch`.

**Online games.** No randomizer for `Pattern=Random` or `Repeat=Random`:
take the colour from a deterministic hash, such as the object's unique ID
plus the cycle step. Then every player in an online game sees the same
colours, and the synced randomizer is never touched.

**State.** The rule an object was created under, and its cycle position, is
per-object data. It must be kept in an extension map and survive save/load.

**Rex's answers (2026-10-30).** Each is quoted verbatim, then what the
builder takes from it. Where the second part is a reading of the words, it
says so; confirm a reading with Rex if building on it would be costly.

1. **Cycle scope.** "Color cycle how I described it is up to the user, but by
   default it should be continuous rather than limited."
   - The scope is an INI setting on the cycle section (a name such as
     `RemapColors.Scope=Game|House|Source` is only a suggestion).
   - Rex asked for context, got the two-players example, and chose
     (2026-10-30): "Default: each player has their own place in the cycle,
     and each starts at the first colour."
   - So by default each house keeps its own place in the cycle, and every
     house starts at the first colour. A cycle never stops: `Repeat=` decides
     where it restarts. Game-wide and per-source scopes are the other values
     of the scope setting.
   - Reading: "the first colour" is the first one the pattern yields. That is
     the list's first entry under `Increment`, its last under `Decrement`, and
     the shuffle's first under `Random`.
2. **`Repeat=`.** "Where in the cycle does it restart."
   - `Repeat=` names the entry the cycle restarts from after its last colour:
     `Beginning` and `End` are the list's first and last entries, `Center` the
     middle one, and `Random` a random entry at each restart. `First` and
     `Last` are the first and last colours the cycle actually produced, which
     differ from `Beginning` and `End` under `Pattern=Random` (Rex's note in
     the spec).
   - Builder's choices, to document: `Center` of an even count rounds down.
     `Increment` with `Repeat=End` keeps the last colour for good, and
     `Decrement` with `Repeat=Beginning` keeps the first. Both follow from the
     definition and are not errors.
   - Reading: under `Pattern=Random` the list only "runs out" if Random is a
     shuffle, each colour once per pass. Treat it as a shuffle.
3. **Palette and remap together.** "I want to say yes but we can make this
   toggle-able."
   - By default a remap rule and a `PaletteSwitch` rule are two channels and
     both apply, even when they come from different sources. A toggle makes a
     rule replace whatever the object had, in full.
   - So "if they conflict" in the spec means two rules on the same channel.
4. **Precedence.** "It should be impossible from how I'm seeing it. Can you
   give an example of when there's overlaps?" Answered: see *Overlaps*
   below.
5. **`Invoker` with no invoker.** "Neutral/Civilian."
   - Objects nobody invoked, such as map-placed ones or ones a trigger
     creates, use the neutral (civilian) house's colour, the colour a
     map-placed civilian shows. Confirm which house that is in the loaded
     mod. An AI that fires a superweapon is its invoker.
6. **Remap on a switched palette.** "It should try."
   - Remap pixels on a `PaletteSwitch` palette still take the rule's colour
     when that palette can be remapped. When it can't, show the palette's own
     colours, log it once per palette, and never fail.

**Overlaps (sent to Rex 2026-10-30, for decision 4).** Rex is right for a
single creation: an object comes out of one factory, one superweapon or one
`FreeUnit=`, plus its own type's tag, and he has ranked each of those over the
type. Two rules reach one object only along a chain, when an object that
already has a rule makes, copies or turns into another:
- *A superweapon delivers a refinery.* `Deliver.Types=GAREFN` with
  `ColorRules=Color_RemapInvoker` gives the refinery the invoker's colour. It
  still hands out its free CMIN (`BuildingClass::Place`; Ares grants it once,
  `Ext/SWType/Hooks.Legacy.cpp:889`), and that CMIN gets GAREFN's
  `FreeUnit.ColorRules=Color_Cycle01`. It also came, one step back, from the
  superweapon. Cycle or invoker?
- *Cloning.* Infantry built at a barracks with `Factory.ColorRules` comes out
  yellow. A cloning facility copies it (`BuildingExt::KickOutClones`,
  `Ext/Building/Body.cpp:1194`), and the copy leaves the vats, not the
  barracks. Same yellow, the next colour in the cycle, or its own type's rule?
- *Deploying.* An AMCV with `ColorRules=Color_Cycle01` comes out yellow. When
  it deploys, the engine removes the unit and creates a new construction-yard
  object. Does the yard keep yellow or use its own type's rule? When it packs
  up again, does the new MCV get yellow back or the next colour? Crew leaving
  a destroyed vehicle and a carrier's aircraft raise the same question.

**Rex's overlap answers (2026-10-30), verbatim:**
- Refinery: "FreeUnit belongs to the building, so the miner should follow its
  own rules. The building lists to the superweapon, then it delivers a free
  unit, that free unit doesn't come from the superweapon."
- Cloning: "If it didn't come from the factory, the factory rules don't
  apply."
- Deploying: "I'd say normally no, the building will have its own rule just
  like the vehicle."
- All three: "For all three cases, they could all come with three separate
  tags to enforce the color to come from these cases instead of listening to
  my defaults."
- Owner changes: "I would say by default, yes."

**What the builder takes from them**
- By default no rule passes along a chain. A rule applies only to what comes
  directly out of the source that carries it:
  - the free CMIN gets GAREFN's `FreeUnit.ColorRules`, then its own type's
    rule, and never the superweapon's;
  - a clone gets its own type's rule, and never the barracks'
    `Factory.ColorRules`;
  - a deployed yard uses its own type's rule. An MCV that packs up again
    starts afresh on `AMCV`'s rule, so under a cycle it takes the next colour.
  - Reading: crew and a carrier's aircraft follow the same default.
- My recommendation was that copies and deploys keep their colour. Rex didn't
  take it: keeping the colour is opt-in instead, with three tags, one per
  case. The names and where they go are suggestions only:
  - `FreeUnit.ColorRules.Inherit=yes` on the building: its free units copy
    the building's colour, such as the invoker colour a superweapon gave it;
  - `Cloning.ColorRules.Inherit=yes` on the cloning facility: clones copy the
    original's colour;
  - `Deploy.ColorRules.Inherit=yes` on the type that deploys or packs up: the
    new object keeps the old one's colour. On `AMCV` it covers MCV → yard; on
    `GACNST` it covers yard → MCV.
  - Crew and spawned aircraft got no tag. The same pattern fits if wanted.
- Owner changes: by default a rule stays when the owner changes.
  - An `Owner` rule follows the new owner, because that is what it means.
  - A cycle colour, an `Invoker` colour and a `PaletteSwitch` stay. A
    mind-controlled zombie keeps its invoker's colour.
  - "By default" leaves room for a tag that drops the rule on an owner
    change. It hasn't been asked for.

**Nothing is open for Rex.** The lines marked *Reading* and *Builder's
choices* are interpretations, not his words. Follow them unless he says
otherwise, and say so in the docs.

---

## 2. One sound short with the listening test installed — waiting on a game

The band pick, the delay and the echo were confirmed in game on 2026-10-26
(CHANGELOG). The engine counted 820 sounds against 821 distinct
`[SoundList]` names, though, and the offline checks found no cause. The
deployed DLL now logs `[SoundList] <key>=<name> did not become a sound` at
load. Read that line after the next game, then fix the cause (in the baker if
it is ours). Only then widen the test beyond Explosion14.
