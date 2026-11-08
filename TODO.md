# CosmeticExt — TODO

Newest request first. Each item keeps Rex's words verbatim, followed by notes
for whoever builds it. The notes are leads and open questions. They decide
nothing that Rex hasn't.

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
