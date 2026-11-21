# THE LAST SIGNAL — Project Report

Offline, single-player, first-person psychological horror game for Android (Unity 6.6, URP).
**Five playable levels** (the brief asked for three; the project owner changed this on 18 Nov 2026 —
see `Docs/Upgrade_Plan.md`), followed by an ending (credits are on the main menu).

---

## 1. How to play

| | Phone (touch) | Editor / PC |
|---|---|---|
| Move | Left-side floating joystick | W A S D / arrow keys |
| Look | Drag on the right side of the screen | Mouse (click the Game view first) |
| Interact | **USE** | E |
| Run | **RUN** (toggle; stops when you stop moving) | Hold Left Shift |
| Crouch | **HIDE / CROUCH** | C or Left Ctrl |
| Hold breath (only while hidden) | **HOLD BREATH** (hold) | Hold Space |
| Flashlight | **LIGHT** | F |
| Inventory + journal | **BAG** | I or Tab |
| Keypads / safes | On-screen keypad | Number keys, Enter, Backspace, Esc |
| Pause | **II** | Esc |

Start from `Assets/Scenes/MainMenu.unity` → **New Game**. Scene order:
MainMenu → Level01_Station → Level02_Basement → Level03_Quarters → Level04_BurnedWing → Level05_Tower → Ending.

## 2. Story and levels

Alex returns to Northpoint Radio Station, where his sister Maya disappeared during a storm and fire ten years ago
(the family lived in the station's staff quarters; their father, Daniel, was the station's radio technician).
Something in the static — The Echo — copies voices. Each level adds evidence; the core story is unchanged:
Alex learns Maya saved him during the fire, broadcasts her final recording, shuts the rig down and escapes.

| Level | Difficulty | Route | Main puzzle (deduction) | Threat |
|---|---|---|---|---|
| 1 – The Abandoned Station | Easy | Rainy exterior → foyer → reception + office → service corridor → control room → basement | **Breakers**: six unlabelled breakers. The fuse-box sticker says *anything feeding the tower stays down*; the circuit diagram in the manager's office says which breaker feeds what (B1 up, B2 up, B3 down, B4 up, B5 down, B6 down). **Keypad**: Dad's note says the code is the time the last person signed out on the storm night → visitor log: Alex, 02:47 → **0247** | None; footsteps overhead, falling binder, bursting bulb, The Echo's shadow |
| 2 – The Underground Secrets | Medium | Corridors, storage, flooded section, pump room → generator chamber → elevator | **Generator**: find 3 parts; the start-up card is torn — second half in the pump room. Fuel valve → prime until the pressure needle is in the **green** → choke → starter. Over-priming floods it; a stall resets and is loud | The Echo patrols, listens, checks lockers; Maya glimpsed; a pipe crashes into the water and draws it |
| 3 – The Living Quarters (new) | Medium-hard | Lift lobby → long hallway; kids' room, bathroom, parents' room, kitchen, Dad's study, storage → fire door | **Dad's safe**: logbook — *the night everything ended, month first*; kitchen calendar — 14 October circled → **1014** → fire door key | The Echo active in the hallway; wardrobes/pantry; opening the safe bursts the lamps, slams the door and brings it |
| 4 – The Burned Wing (new) | Hard | Collapsed corridor → detour through the burned west office → Studio A (Maya's scorched tape) → junction room → tower stairs | **Junction J-4**: schematic (which feeds reach which lines) + fire marshal's report (what burned) → only **FEED B → LINE 3 → LIFT** works. Then The Echo hunts you to the stairs | Faster, more alert Echo; falling beam; heavy smoke |
| 5 – The Last Transmission | Hardest | Tower corridor → equipment + antenna rooms → broadcast chamber → escape | **Frequency**: refit 3 modules, tune to Dad's channel: "one-oh-three point-" (Level 2 tape, rest lost in static) + "always ended on seven" (Maya's diary, Level 3) → **103.7**, transmit; final recording (Maya appears beside the transmitter); shutdown; escape chase | Most alert Echo; hunt after shutdown |

**Intro** (`IntroBuilder`, `IntroSequence`, about 3 minutes, skippable at any time): 11:47 PM in Alex's flat, rain on the
window and a ticking clock (a wall clock that really runs, with a tick every second). Dad's old radio on the sideboard
switches itself on and, through the static, Maya says *"Alex... can you hear me?"* The player walks to the radio
(objective "Go to the radio"); she begs him to come back to Northpoint "before it finds me", and the radio dies with its
dial stuck on **103.7** (Dad's channel; the player cannot know why that matters until Level 5). The player then looks at
the old family photo beside the radio (rendered in the editor from the station, hill and mast, then aged like a print;
`PhotoArt`; the same photo hangs framed on the wall in Level 3), puts it down, and the screen goes black on THE LAST SIGNAL.
Then the drive: a forest road in the storm seen from the driver's seat (wipers, rain on the glass, the car radio hunting
between stations), the mast and its red beacon showing in a lightning flash, and the car stopping at the Northpoint gate.
Level 1 starts beside the driver's door of the parked car (a right-hand-drive saloon built in code, `CarModel`: smooth
body, wheel arches, tinted glass with the cabin inside) with the objective "Find the source of the
transmission". Level 1 opens with one unbroken shot through Alex's eyes (`ArrivalCutscene`, no control, no HUD): his view
turns and narrows onto the lit upstairs window, where a dark figure stands watching him (the outline of a young woman,
long hair and a long dress, seen through a net curtain: it could be Maya, or not); it turns and walks past the second
window and out of sight while he says "Who is that?... Maya? Is that you?"; then his view widens back and play begins
(once per run). The street lamp in the yard lights the path and never holds steady: it stutters and buzzes (`FailingLamp`).
The yard's back is Northpoint's gate (`GateKit`, the same gate the car stops at in the intro) standing open where Alex
drove in, with chain-link fencing and the forest road beyond; he won't go back out. The front door swings shut behind Alex. The intro never shows The Echo and never says whether Maya is alive.
The storm in Level 1 is a real outdoor downpour with separate thunder; it is loud in the yard and in the doorway and
fades and goes muffled step by step the further Alex walks in from the entrance (`RainAmbience`), quieter still once
the front door has swung shut, and almost gone in the basement.
Look and sound (`IntroDressing`): the flat is lived-in (heavy curtains, a radiator, books, a laptop glowing on the table
beside a takeaway box and a glass of whisky, a coat by the door, paler squares where pictures used to hang) and lit by the
floor lamp and the cold light through the rain-streaked window, which throws the window frame across the room; dust hangs
in the lamp light and the city outside is soft, out-of-focus lights. Each part has its own grade: warm lamp over cold
shadows with soft focus outside for the flat, cold and wet for the drive. The drive has a storm-cloud sky that the
lightning lights up, a forked bolt over the hills, mist along the road, headlight beams in the rain, reflector posts,
lit gauges and a charm swinging from the mirror. Sound: a real wall clock, rain on the glass, the radio; no music over the photo; the title (no subtitle) comes in on a
burst of static, the game's logo, the light on top of its tower a red beacon blinking with a radio transmitter pulse (`TitleBeacon`;
the main menu shows the same logo, blinking silently; the menu has no credits page); in the car (right-hand drive, keeping left; radio off, no music), the engine, the wipers
on each sweep, rain on the roof, thunder, and the engine idling and switching off at the gate.

Ending: sunrise epilogue at Maya's memorial — *"I heard you this time, Maya. Goodbye."* — then THE END. No sequel hook.
The ending (`EndingBuilder`, `EndingSequence`): dawn on a grassy hillside above the radio station, three months later.
The sun rises behind the station's lattice mast (red beacon blinking) while low mist thins and dust glints in the light;
the camera drifts in, slightly hand-held, to a weathered granite headstone with engraved letters, flowers in a jar and a
candle flickering in a lantern; the cassette appears beside it (with a soft click) as Alex lays it down; the view lifts
to the sunrise, THE END fades in and stays over the fade to black, then MAIN MENU. Long grass with wildflowers, a
treeline of broadleaf trees and conifers, an old post-and-rail fence. Filmic grading (ACES, bloom, warm white balance,
soft depth of field). Sound: dawn birdsong, wind in the grass and a quiet music bed. No credits (main menu → Credits).

**Journal.** Key facts from notes and recordings are written to the journal (shown in the inventory), so
clues found in earlier levels (the 02:47 sign-out, "one-oh-three", ".7") are never lost.

## 3. Architecture

Small components under `Assets/Scripts/`, one runtime assembly (`LastSignal.Runtime`), namespaces per folder.

| Area | Main scripts |
|---|---|
| Player | `PlayerInputRouter` (touch + keyboard/mouse), `PlayerController`, `PlayerLook`, `FlashlightController`, `PlayerBreath` (hold breath, gasp, scared breathing), `PlayerBody` (visible body, torch arm, two-bone IK hand reach, head-anchored), `CameraMotion` (head bob, breathing sway), `HandheldSway` |
| Interaction | `IInteractable`, `PlayerInteractor` (camera sphere cast + touch point), `PickupItem`, `Door` (open, slam), `NoteInteractable`, `ItemSlot`, `TapePlayer`, `ActionButton`, `HidingSpot`, `BatteryPickup` |
| Puzzles | `BreakerPuzzle` + `BreakerSwitch`, `GeneratorPuzzle` (primer + pressure gauge), `CodeLock` (keypads/safes), `JunctionPuzzle` + `SelectorSwitch`, `FrequencyPuzzle` |
| Enemy | `EchoAIController`, `EchoPresence` (posture, twitches, eyes, smoke, lamp flicker), `EchoHuntTrigger`, `NoiseSystem`, `NoiseEmitter`, `SurfaceNoiseZone` |
| Environment | `PowerGroup`, `FlickerLight`, `ShadowSighting` (apparitions/glimpses), `ScareEvent` (scripted scares) |
| Game flow | `GameFlowManager` (persistent: scenes, fades, checkpoints, retry, world flags, legacy-save mapping), `LevelController`, `ObjectiveManager`, `Checkpoint`, `TriggerZone`, `LevelExit`, `StoryEvents` (incl. journal clues), `FlagActivator`, `ElevatorSequence`, `FinaleSequence`, `EndingSequence` |
| Save | `GameState`, `SaveManager` (local JSON), `GameSettings` (PlayerPrefs) |
| Audio | `AudioManager` (ambience + threat loop), `SoundBank` (recordings with variations), `SubtitleManager`, `PlaceholderClips` (fallbacks + generated breathing/gasp) |
| UI | `HUDController`, `StoryHUD` (subtitles, notes, inventory + journal, breath meter), `CodePanelUI`, `MobileInputUI`, `VirtualJoystick`, `TouchLookArea`, `MobileButton`, `SafeAreaFitter`, `SettingsPanelUI`, `MainMenuController` |

**Checkpoints and saving.** Progress is stored as world flags (`door:`, `taken:`, `puzzle:`, `code:`, `played:`,
`clue:`, `scare:` …) plus inventory, objective and battery. Objects restore themselves from flags on load,
silently, so a reload never repeats story events or scares. Saves are local only. A save made before the
five-level update (scene `Level03_Tower`) continues in `Level05_Tower`.

**Scene building.** Every game scene is generated by editor code (`Assets/Scripts/Editor/`):
**The Last Signal → Build → Build All Game Scenes** rebuilds the Player/HUD/Echo/apparition prefabs, the
main menu, all five levels (with NavMesh bakes and post-processing profiles), the ending, and the build
scene list. Level layout changes are made in the builder scripts (`Level1Builder` … `Level5Builder`), then
the scenes are rebuilt.

## 4. The Echo (enemy AI)

A NavMesh agent with a state machine, a pacing "director" and an animated body.

| State | Behaviour | Leaves when |
|---|---|---|
| Patrol | Walks waypoints in an unpredictable order, pausing at each | Sees the player → Chase; hears noise → Investigate |
| Investigate | Walks to the noise (remembers the last few noise spots) | Sees the player → Chase; arrives → Listen |
| Listen | Stands still, slowly turning, listening | Hears more → Investigate; timer → Search |
| Chase | Follows the player at an erratic pace (surges and hesitations) | Loses sight, player hides, or time runs out → Search; reaches the player → caught |
| Search | Wanders the area, re-checks remembered noises; may decide to inspect a nearby hiding spot | Timer → Return |
| Inspect | Stands at the player's hiding spot. If the player is not holding their breath after a moment, gasps when their breath runs out, or has the torch on (light through the gaps), it finds them | Inspection ends → Search (or back to Hunt) |
| Return | Walks back to the nearest waypoint | Arrives → Patrol |
| Hunt (scripted escapes) | Knows roughly where the player is; prowls instead of camping a hiding spot | Player reaches the exit |

**Director:** if The Echo has been far from the player for a long time it gets a *vague* hint of their area
(never the exact spot); after a long time close by without a chase it backs off to a distant waypoint, so
tension rises and falls. **Lure:** every so often it calls out in Maya's voice from where it stands.

**Torch light from a hiding place:** a torch left on inside a locker or wardrobe shines out of the front (a faint glow
outside the vents; a hint appears on hiding). If The Echo is in front of it, facing it, within 8 m with a clear view, it
comes straight over to inspect, from any state including a hunt, and finds the player if the torch is still on when it
gets there, even if they hold their breath. Turning the torch off in time (and holding breath) keeps them safe.

Fairness rules: sight needs a clear line and is reduced when crouching (longer with the flashlight on); walls
muffle noise; it never sees a hidden player and never catches one except through an inspection the player
was warned about ("Something is coming to check your hiding place...", then "It's right outside. Hold your breath!"
when it arrives, so a held breath lasts the inspection); heartbeat, breathing, red screen-edge
pulse and stuttering lamps warn before it arrives; after a checkpoint reload it restarts at least 15 m away
with a 4-second grace period.

| Tuning | L2 | L3 | L4 | L5 |
|---|---|---|---|---|
| Sight range / angle | 10 m / 100° | 12 m / 110° | 13 m / 120° | 13 m / 120° |
| Hearing multiplier | 1.0 | 1.15 | 1.35 | 1.3 |
| Inspection at a hiding spot (breath lasts 10 s) | 3 s | 3 s | 3.5 s | 3.5 s |
| Patrol / chase speed (player walks 2.2, sprints 4.0) | 1.2 / 3.2 | 1.35 / 3.35 | 1.45 / 3.5 | 1.5 / 3.5 m/s |
| Chance to inspect a nearby hiding spot | 35 % | 50 % | 65 % | 70 % |
| Director hint after / lure every | 55 s / 75 s | 45 s / 55 s | 30 s / 40 s | 35 s / 45 s |

Player noise per step: sprint 10 m, walk 4 m, crouch 1.2 m (×2 in water). Puzzle mistakes (keypad buzz,
generator stall, junction arc) and some scares also make noise.

**Voice:** wordless whispers when it starts a chase or vanishes, and a strangled, choking gasp when it catches you
(BigSoundBank). Sounds still ringing from a catch are cut off when you respawn.

**Body:** a Mixamo character (`Echo.fbx`) stretched tall (×1.15 high, ×0.95 wide), all black, hunched, with long
arms and long fingers, a cocked head, random head twitches, glowing eyes (red when hunting) and smoke; animations blend
idle / walk / lurching jog / run by speed, with the zombie idle for listening, the attack for inspecting a hiding place
and the scream for the catch. **Movement:** the supplied "Zombie Walk" clip has no leg movement at all (its legs hold one
pose, so the Echo glided over the floor), and the Echo's clips had been crushed to two keys each by keyframe reduction; they
are now imported uncompressed, the walk is Alex's walking clip (hunched and long-armed by `EchoPresence`), and each gait is
played at the speed that matches its real movement (walk 1.3, jog 2.1, run 3.3 m/s) so the feet stay planted.
**Monster gait** (`MonsterGait`, on top of the walk and faded out as it breaks into the zombie run): it limps, the bad
right leg swinging through slowly and turned out with its toes dragging while the good leg hurries; the body lurches over
whichever leg is planted and folds forward on the bad one; the long arms hang dead in front of it and swing a beat behind;
the right shoulder sags and the head lolls with the lurch. **Footsteps** sound the moment a foot lands (heavy, pitched-down bare steps, now and then a creaking board), not on a timer. (A wall-and-ceiling crawl was tried and removed at the owner's request.)

## 5. Visuals, first-person presence and fear

- Poly Haven CC0 PBR textures (1K colour + normal) on world-scaled UVs; dark ambient and fog; post-processing
  (colour grading + vignette) on both presets. The flashlight is essential in most rooms.
- Flashlight: spot light with **real-time hard shadows on Low and Medium** (owner's decision); battery drain
  from Level 2.
- Alex's visible body: the Mixamo "Remy" character with walk, run, crouch and "running with torch" animations.
  When the torch is on he holds it up in his left hand (IK to a grip in front of the view); the right hand reaches
  the exact point being used (switches, items, doors), leaning the chest in when it is slightly out of reach; both
  hands push doors when the torch is off. The torch beam does not light the body (URP rendering layers); room lights
  and a dim body-only fill light do. The body uses its own matte URP materials built from Remy's textures (the imported
  ones used a specular setup with colour-imported normal maps, which left the body black or flat blue-grey). Humanoid avatars are built from the scaled skeletons (`MixamoSetup.BuiltAvatar`)
  because the importer's own avatars for these files kept a centimetre scale.
- Flashlight beam: 68° cone (30° bright centre), 26 m range, brighter than before.
- Camera: footstep bob and sway, breathing rise that quickens with danger, stillness while holding breath; the
  light lags slightly behind fast turns.
- Abandoned, lived-in rooms: real CC0 props (boxes, crates, barrels, tipped chairs, shelves, a wheelchair, dead rats,
  charred furniture in the burned wing) plus generated grime merged into a few meshes per level: water streaks,
  grime along wall bottoms, floor stains, puddles, mould, cracks, cobwebs in corners, soot, claw scratches, scattered
  papers and debris.
- Notes are handwritten (Caveat font) on six kinds of paper, picked per note: aged page, lined notebook page with
  punched holes (blue biro), graph paper (pencil), office memo with a printed header (typed), crumpled brown scrap
  with a torn edge (red-brown ink), water-damaged page with a burnt corner.
- A note lying on a desk or the floor is picked up (only within arm's reach, 1.4 m, like every hand-held pickup):
  Alex's right hand reaches the sheet where it lies, then brings it up in front of his face, holding its lower edge
  from behind so the writing stays clear, lit by a dim reading light (the game is paused; the hand IK runs on
  unscaled time). "PUT BACK" carries it back exactly where it was. Paper rustles when picked up and put down.
- Hands really hold things: each finger joint's bend axis is measured from the rig, so the left hand closes into a
  fist round the torch handle (knuckles along it) and the right hand grips a sheet; the hand is turned and placed
  so the fist or fingers sit on the object, not beside it.
  Notes pinned to walls open the full-screen reader on the matching paper.
- Room and area names hang on burnt-edged wooden boards on wires (a little crooked; slid down clear of pipes and
  wired to the real ceiling after the level is built); small labels on fuse boxes, controls and machines sit on
  worn brass tags.
- Keypads look like old mechanical door keypads: olive steel plate with screws, a counter window, black keys with
  a cross (clear) and a tick (enter), and green/red indicator lamps (green holds a moment before it opens, red
  flashes on a wrong code).
- Cobwebs stretched across the upper corners of almost every room (15–29 per level), double-sided, with loose
  strands hanging beside them. Each web takes its own pattern from 16 (classic orb, torn off-centre orb, tangle,
  sheet, broken orb with a hole, old slack web, tent web, small orb on guy lines), turned and sized at random;
  all in one atlas, so still one draw call per level.
- Life in the building (`AmbientLife`): every 18–40 s, where Alex is looking and never during a chase, a mouse darts
  across the floor or along a table or desk top squeaking (a big rat, ~30 cm), a rat gnaws inside the wall beside him, or a spider lowers itself on a thread in front
  of his face and climbs back up. 8–10 spiders sit on the walls and ceilings of each level and scuttle now and then.
  None of it makes noise The Echo hears. (Birds were tried and removed at the owner's request.)
- Bad wiring (`RoomLightFlicker`): every hall and room light has its own random timer (every 14–40 s) and stutters for
  a few seconds when its turn comes and Alex is within 22 m (dips, brief blackouts, starter clicks); at most two at
  once, never one The Echo is already disturbing, never the red emergency lamps.
- Doors take 1.5 s to swing open and their creak is cut to the same 1.5 s. Doors are used within 1.6 m; notes, items and
  batteries within 1.4 m; machines, fuse boxes, switches and keypads keep the full 2.2 m.
- Level 1 outside: an old street light (pole on a base, arm over the path, lamp head with a glowing bowl; the light
  hangs under the bowl). Steady rain with distant thunder every 40–85 s (the old rain loop rumbled every few seconds).
- Tapes: the PLAY key clunks down, the tape hisses and whirs under the voices, and the key pops up at the end.
- Signs: board text keeps its line breaks and is shrunk until every line fits; the board is then sized to the text
  (a test checks every board and tag in all five levels).
- Water: the Level 2 flood and every puddle in every level are water zones; steps there splash (real wading
  recordings) and carry a little further.
- Level 1 ends with a real flight of nine concrete steps (about 1.5 m) down into the dark behind the basement door,
  with pipe handrails; Level 2 starts at the bottom.
- Distant flickering lights: three dying fluorescent tubes per level, far down the longest corridors and rooms.
  They sputter on with the click of a failing starter, hum while lit, die, and go dark when Alex comes within 5 m.
- Real recorded sounds (BigSoundBank, CC0) for footsteps on concrete and in water, creaking doors, lockers and
  wardrobes, creaking boards for the "someone upstairs" scare, Alex's frightened breathing and gasp, paper picked up
  and put down, mice squeaking, a rat gnawing inside a wall, fluorescent tube clicks and hum, and birds waking at
  sunrise in the ending. The editor tool
  `SoundCuts` (menu *The Last Signal/Audio/Cut BigSoundBank Sounds*) cuts them from the original takes: single steps
  and squeaks found at their peaks, the loudest stretch of long takes, seamless loops for breathing and the hum.
- Being caught: no punch — The Echo is suddenly in your face, towering; your view is wrenched up to it, its long hands
  close around your head, it shrieks and the picture tears into static and goes black.
- Scripted fear: footsteps on the floor above, falling objects, slamming doors, bursting lamps, whispers and radio
  voices, glimpses of Maya's ghost that vanish when looked at, The Echo's shadow, Maya beside the transmitter while
  her final recording plays.

## 6. Mobile and performance decisions

- URP **Low** and **Medium** presets (Android defaults to Medium). HDR off. Additional-light shadow atlas 512 (Low) / 1024 (Medium); soft shadows off.
- Compact indoor levels with doors and bends; few practical lights; most lights without shadows.
- Two skinned characters at most (Mixamo Remy for Alex and the Mixamo Echo character; vertex counts to be checked in the profiler on a phone). Smoke and ember particle systems are capped at 30–50 particles; the Level 1 outdoor rain uses up to 1,200 tiny stretched particles.
- Creatures are a few primitive shapes each (the mouse is the CC0 rat model), pooled (one of each, reused), with no colliders or shadows. Each level gets three extra point lights for the flickering tubes; they are disabled whenever the tube is dead (most of the time).
- Compressed audio (Vorbis; long ambiences streamed), 1K compressed textures.
- 30 FPS target (`AppBootstrap`), screen kept awake, landscape only, safe-area aware HUD.
- No per-frame allocations in gameplay code (cached strings, non-alloc physics queries).
- **Not yet done:** profiling on a real phone; baked lighting; removing unused template packages (kept at the owner's request).

## 7. Testing

### Automated (Unity Test Framework, Play Mode) — 27 tests, all passing

| Test | What it proves |
|---|---|
| Prefab_ReferencesAreWired | Player prefab components and references are connected |
| Move_Forward_MovesPlayer, Sprint_IsFasterThanWalk | Movement and sprint |
| Crouch_LowersHeight_AndHeadroomBlocksStanding | Crouch; standing up is blocked under low ceilings |
| Flashlight_RequiresPickup_ThenToggles | Flashlight only works after pickup |
| Interactor_TargetsPickup_WhileInsideStoryTrigger | Story trigger volumes never block interaction |
| Switch_TogglesLight_ThroughInteractor | Interactor targeting and use |
| Body_HandReachesForWhatIsUsed | The right hand physically reaches what the player uses, then returns |
| Joystick_DragToEdge_GivesFullForwardInput | Virtual joystick output |
| Pause_FreezesTime_AndBlocksInput | Pause |
| Level1_CriticalPath_ReachesLevel2 | Level 1 incl. wrong breaker patterns, power but no keypad code, wrong code, code 0247 |
| Level2_CriticalPath_ReachesLevel3 | Level 2 incl. priming with fuel off, choke without pressure, flooding, wrong order |
| Level3_Quarters_CriticalPath_ReachesLevel4 | Level 3 incl. locked fire door, logbook → journal + objective, day-first code rejected, 1014 |
| Level4_BurnedWing_CriticalPath_ReachesLevel5 | Level 4 incl. dead routes (A, C), selector wrap-around, B-3-LIFT, stair door |
| Level5_Tower_CriticalPath_ReachesEnding | Level 5 incl. wrong frequency, final recording, shutdown, escape; save cleared |
| Echo_RestartsFarAway_AfterCheckpointRetry | Fair restart distance and grace period |
| Echo_Chases_LosesHiddenPlayer_Investigates_AndCatches | Sight → chase; hiding → search; noise → investigate; catch → game over → retry |
| Echo_InspectsHidingSpot_HoldingBreathKeepsPlayerSafe | Inspection + holding breath = safe |
| Echo_InspectsHidingSpot_FindsBreathingPlayer | Inspection without holding breath = found |
| Echo_SeesTorchLightFromLocker_AndFindsPlayerHoldingBreath | A lit torch in a locker is seen from in front; it inspects and finds the player despite the held breath |
| Sounds_BigSoundBankRecordingsArePresent | Every recorded sound the game asks for exists (footsteps, door creaks, water, paper, mice, breathing, tubes, dawn) |
| AmbientLife_MouseRatAndSpider_AppearAndLeave | Mouse, gnawing rat and dropping spider all start in a clear corridor and leave again; a tube goes dark when Alex is under it |
| Note_PickedUpReadInHand_AndPutBack | A desk note lifts to the face with its words on it, the hand holds it while paused, and it goes back exactly where it was |
| Signs_TextFitsOnEveryBoard | In all five levels, every hanging board and brass tag is big enough for all of its letters |
| NewGame_PlaysIntro_AndSkipReachesLevel1 | New game loads the intro (no Echo in it); skipping it starts Level 1 |
| Echo_Walks_LegsSwingAndFeetLandWithSteps | While it patrols, its foot swings back and forth (not gliding) and every footfall makes a step sound |
| Water_PuddleMakesStepsSplash | Standing in a puddle switches steps to splashes and makes them carry further |

The walkthrough tests call interactions directly; they prove logic and scene flow, not that every object is
easy to reach by walking and aiming. That needs a human play-through.

### Device testing (fill in after testing on a phone)

| Device model | Android version | Preset | Observed FPS | Issues |
|---|---|---|---|---|
| | | Low | | |
| | | Medium | | |

## 8. Assets and packages

| Item | Source / licence |
|---|---|
| Level geometry, UI sprites, materials | Created in this project (generated by editor scripts) |
| Surface textures (concrete, plaster, planks, rusty metal, tiles, carpet, burned ground …) | **Poly Haven** (polyhaven.com) — **CC0** (`Assets/Art/Textures/PolyHaven/CREDITS.txt`) |
| Alex's body (Remy) and The Echo (character + zombie animations), Alex's walk/run/crouch/torch animations | **Adobe Mixamo** (mixamo.com) — free to use in games under the Adobe/Mixamo terms; the raw files must not be redistributed on their own (keep the repository private) |
| Maya's ghost, fallback bodies (mesh + animations) | **Quaternius — Universal Animation Library (Standard)** — **CC0** (`Assets/Art/Models/Echo/Quaternius_UAL_License.txt`) |
| Props and furniture (38 models): boxes, crates, barrels, chairs, desks, tables, beds, sofa, shelves, cabinets, TV, wheelchair, trash bags, cans, rats, electrical cabinets, compressor, generator, pipes, propane tanks, radio, circuit boards, stove, mirror, ceiling fittings, wet-floor sign | **Poly Haven** models — **CC0** (`Assets/Art/Models/Props/CREDITS.txt`) |
| Fridge, bathtub, sink, safe, lockers and wardrobes (with swinging doors), reel-to-reel tape decks, machine vents/lights | Built in code from primitives and the CC0 textures (`Fixtures`, `BuildKit.Locker`) |
| Spiders, flickering tube fittings, sign boards, keypad, basement stairs | Built in code from primitives (`Wildlife`, `BuildKit`, `GamePrefabs`, `Level1Builder`) |
| Handwriting font for notes: Caveat | Google Fonts, The Caveat Project Authors — **SIL Open Font License 1.1** (`Assets/Art/Fonts/Caveat/OFL.txt`) |
| Aged paper, stains, drips, mould, cracks, cobwebs, soot, scratches, static | Generated in code by editor scripts (`PaperArt`, `Dressing`) |
| Impacts, switches, latches, pickups, sparks, generator, elevator, glitches | Kenney (kenney.nl) — **CC0** |
| Footsteps (concrete and water), creaking doors and boards, breathing, gasp, paper, mouse, rat, fluorescent tubes, birds at dawn, rain, distant thunder, cassette deck, The Echo's whispers, choking gasp (now only its shutdown scream) | Joseph Sardin, **BigSoundBank.com** — **CC0** (originals in `Assets/Audio/Source/BigSoundBank/`, by sound id; not in the build) |
| Basement ambience | "Loopable Dungeon Ambience", OpenGameArt.org — **CC0** |
| The Echo ghostly voice, wind | Joseph Sardin (BigSoundBank / LaSonotheque) via Wikimedia Commons — **CC0** |
| Heartbeat | "Heartbeat.ogg" by HerbertBoland, Wikimedia Commons — **CC BY 3.0** (credited in game) |
| Electrical hum | "MainsBrum50Hz.ogg", Wikimedia Commons — **Public domain** |
| Spider skittering, fallback sounds when a recording is missing | Generated in code (`PlaceholderClips`) |
| Intro and Level 1 arrival: asphalt_02, beige_wall_001, brown_planks_05, dirty_carpet, concrete_wall_004 | **Poly Haven** — **CC0** (`Assets/Art/Textures/PolyHaven/CREDITS.txt`) |
| Level 1 storm: heavy rain and thunder (0740), thunderclaps (3181, 3184); title beacon: Eurosignal transmitter (3571) | Joseph Sardin, **BigSoundBank.com** — **CC0** (originals in `Assets/Audio/Source/BigSoundBank/`) |
| Intro: rain on a car roof, car door, radio tuning sweeps and crackle, car interior at 80 km/h (3098), wipers (3112), engine idling and switching off (0557), quartz wall clock (1069) | Joseph Sardin, **BigSoundBank.com** — **CC0** (originals in `Assets/Audio/Source/BigSoundBank/`) |
| Main menu music (`menu.wav`), the radio static heard in the intro and in Level 5's transmitter puzzle (`interference.wav`), the sound when The Echo catches Alex (`echocatch.mp3`) | Provided by the project owner (`Assets/Audio/Resources/Sounds/`); source and licence to be recorded by the owner |
| Intro music: Music_Suspenseful (title), Music_Ethereal (the family theme, also the ending's) | Unity "Get Started" template content (Unity Companion License), from `Assets/SourceFiles/SoundFX` |
| The family photo, Alex's flat, the car and the forest road | Made in code and rendered in the editor (`PhotoArt`, `IntroBuilder`), from the models and textures above |
| Ending ground and headstone: aerial_grass_rock, rock_boulder_dry | **Poly Haven** — **CC0** (`Assets/Art/Textures/PolyHaven/CREDITS.txt`) |
| Ending music bed: Music_Ethereal | Unity "Get Started" template content (Unity Companion License), from `Assets/SourceFiles/SoundFX` |
| Font: Liberation Sans SDF | TextMeshPro default font (SIL Open Font License) |
| Unity 6.6, URP, Input System, uGUI/TextMeshPro, AI Navigation, Test Framework | Unity packages (Unity Companion License / Unity terms) |
| Unity MCP for Unity (CoplayDev, v10.3.0) | Editor-only development tool (MIT) — not part of the game build |
| Template content in `Assets/SourceFiles`, `Assets/Tutorials`, `GetStarted_Scene` | Unity "Get Started" template; not used by the game |

## 9. Known limitations

- Maya's ghost still uses the stylised CC0 mannequin. The spiders are simple shapes (fine in the dark and in motion,
  but not detailed up close). The hand holding a note is posed by IK on the idle animation, not a hand-made grip.
- No voice acting; all story speech is subtitled. Breathing is a generated sound.
- Not yet played end-to-end by a person after the five-level update; not tested on a physical Android device; FPS unmeasured.
- Lighting is real-time only; baked lighting is a future optimisation.
- The brief specified three levels; the five-level structure is the owner's decision and should be confirmed with the assessor.
