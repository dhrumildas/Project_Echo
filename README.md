# Project Wasteland Echo — Full Task Breakdown Checklist

Since the engine is now **Unreal Engine with C++**, I would divide the project like this: first build a **playable vertical slice**, then expand it into the full 10–15 minute exhibition experience. The game’s design should stay focused on a short, linear, atmospheric survival horror experience where mechanics support the final emotional reveal, not mechanical complexity.

The core gameplay loop is:

**Survive → Collect → Repair → Escort → Reveal**

---

# A. PRE-PRODUCTION / PROJECT SETUP

## I. Finalise Technical Direction

### i. Confirm Engine Change
- [ ] Change all project references from **Unity** to **Unreal Engine**.
- [ ] Confirm version: Unreal Engine 5.x.
- [ ] Confirm primary language: **C++**.
- [ ] Use Blueprints only for:
  - [ ] quick level scripting,
  - [ ] animation hookups,
  - [ ] data tweaking,
  - [ ] designer-facing parameters.

### ii. Define Project Type
- [ ] Single-player.
- [ ] First-person.
- [ ] PC build.
- [ ] No multiplayer.
- [ ] No save system needed beyond checkpoints.
- [ ] One complete level.
- [ ] Target length: 10–15 minutes.

### iii. Define Development Style
- [ ] Core systems in C++.
- [ ] Blueprint child classes for tuning.
- [ ] Data-driven setup where useful:
  - [ ] detector targets,
  - [ ] interaction objects,
  - [ ] ROOC zone values,
  - [ ] dog triggers,
  - [ ] story triggers.

---

## II. Unreal Project Creation

### i. Create Base Project
- [ ] Create Unreal project.
- [ ] Choose First Person template or Blank project.
- [ ] Disable unnecessary template weapons if using First Person template.
- [ ] Set project name: `ProjectWastelandEcho`.

### ii. Folder Structure
Create clean folders:

```text
Content/
  Blueprints/
    Player/
    AI/
    Interactables/
    Detector/
    Hazards/
    UI/
    Story/
  C++/
  Maps/
  Materials/
  Meshes/
  Audio/
    Ambience/
    SFX/
    Voice/
    Music/
  Animations/
  VFX/
  Textures/
  Data/
  Cinematics/
```

### iii. C++ Class Structure Planning
Create planned C++ classes:

```text
AWEPlayerCharacter
AWEPlayerController
AWEGameMode
AWEGameState
AWEHUD

UWEHealthComponent
UWEStaminaComponent
UWEInteractionComponent
UWEInventoryComponent
UWEDetectorComponent

AWEInteractableBase
AWESampleObject
AWETechPartPickup
AWEMedkitPickup
AWEDoorInteractable
AWELadderInteractable

AWEROOCZone
AWEDetectorTarget
AWEDogEnemy
AWEBoyCompanion
AWEStoryTrigger
AWECheckpoint
```

---

# B. CORE GAME FRAMEWORK

## I. Game Mode and Flow

### i. Create Game Mode
- [ ] Create `AWEGameMode`.
- [ ] Set default pawn to `AWEPlayerCharacter`.
- [ ] Set player controller to `AWEPlayerController`.
- [ ] Set HUD class to `AWEHUD`.

### ii. Create Main Game State
Track global story stage:

```text
MissionStart
CollectSamples
FindTechParts
DetectorBroken
DetectorRepaired
MeetBoy
FollowBoy
DogChase
TowerAscent
XOCall
FinalScan
BlackoutEnding
DemoOver
```

### iii. Create Story Progression Manager
- [ ] Can be C++ actor or subsystem.
- [ ] Tracks current objective.
- [ ] Fires events when objectives complete.
- [ ] Enables/disables triggers depending on story phase.

### iv. Add Debug Commands
Useful during development:
- [ ] skip to sample phase,
- [ ] skip to boy encounter,
- [ ] trigger dog chase,
- [ ] trigger final scan,
- [ ] refill health,
- [ ] toggle detector state.

---

## II. Save / Checkpoint System

### i. Define Checkpoint Rules
- [ ] No full save/load required.
- [ ] Checkpoint reload only.
- [ ] Checkpoints before:
  - [ ] sample section,
  - [ ] detector repair,
  - [ ] boy encounter,
  - [ ] tunnel,
  - [ ] dog chase,
  - [ ] tower.

### ii. Create `AWECheckpoint`
- [ ] Stores player transform.
- [ ] Stores current story phase.
- [ ] Stores collected samples count.
- [ ] Stores detector state.
- [ ] Stores HP value.

### iii. Death Reload
- [ ] On death:
  - [ ] quick collapse,
  - [ ] fade to black,
  - [ ] reload last checkpoint.

---

# C. PLAYER CONTROLLER AND MOVEMENT

## I. First-Person Character Base

### i. Create `AWEPlayerCharacter`
- [ ] Use `ACharacter`.
- [ ] Add first-person camera.
- [ ] Add capsule.
- [ ] Add movement component.
- [ ] Add interaction component.
- [ ] Add health component.
- [ ] Add stamina component.
- [ ] Add detector component.
- [ ] Add inventory component.

### ii. Camera Setup
- [ ] First-person camera attached to capsule or head socket.
- [ ] FOV around 80–90.
- [ ] Add camera shake support.

### iii. Input Mapping
Using Enhanced Input:

```text
Move
Look
Sprint
Crouch
Interact
UseDetector
UseMedkit
UseSampleKit
Pause
```

---

## II. Movement Abilities

The movement abilities already defined are sprinting, crouching, ladder climbing, and vaulting, with no jumping or advanced movement.

### i. Walking
- [ ] Medium walking speed.
- [ ] Not too slow.
- [ ] Exhibition-friendly pacing.

### ii. Sprinting
- [ ] Short burst sprint.
- [ ] Use stamina.
- [ ] Sprint lasts around 3–5 seconds.
- [ ] Sprint recovers when not sprinting.

### iii. Crouching
- [ ] Toggle or hold crouch.
- [ ] Reduce capsule height.
- [ ] Lower camera.
- [ ] Reduce footstep volume if needed.

### iv. Ladder Climbing
- [ ] Create ladder interactable.
- [ ] Lock player movement to ladder.
- [ ] Move up/down with input.
- [ ] Exit at top platform.
- [ ] Used for watchtower sequence.

### v. Vaulting
- [ ] Detect low obstacle.
- [ ] Trigger short vault motion.
- [ ] Use simple camera movement.
- [ ] Avoid complex parkour.

---

## III. Cinematic Camera Feel

### i. Head Bob
- [ ] Subtle walking bob.
- [ ] Slightly stronger sprint bob.
- [ ] Disable or reduce during story moments.

### ii. Camera Sway
- [ ] Small sway when turning.
- [ ] Not too strong to avoid motion sickness.

### iii. Damage Camera Effects
- [ ] Small camera shake when hurt.
- [ ] Slight camera dip during heavy ROOC exposure.

### iv. Scripted Camera Moments
Used during:
- [ ] detector malfunction,
- [ ] meeting the boy,
- [ ] XO warning,
- [ ] final scan,
- [ ] ending blackout.

---

# D. HEALTH, STAMINA, AND DAMAGE

## I. Health Component

### i. Create `UWEHealthComponent`
Variables:

```text
MaxHealth
CurrentHealth
bIsDead
RadiationCorruption
```

### ii. Health Functions
- [ ] ApplyDamage.
- [ ] Heal.
- [ ] ApplyRadiationDamage.
- [ ] KillPlayer.
- [ ] ResetToCheckpoint.

### iii. Death Event
- [ ] Disable input.
- [ ] Play collapse camera shake.
- [ ] Fade to black.
- [ ] Reload checkpoint.

---

## II. Radiation Corruption

### i. Corruption Value
- [ ] Increases in ROOC zones.
- [ ] Decreases slowly outside ROOC zones.
- [ ] Affects visuals and audio.

### ii. Visual Effects
- [ ] Vignette.
- [ ] Desaturation.
- [ ] Chromatic aberration.
- [ ] Screen distortion.

### iii. Audio Effects
- [ ] Muffled audio.
- [ ] Heavy breathing.
- [ ] Geiger intensity.

---

## III. Stamina Component

### i. Create `UWEStaminaComponent`
Variables:

```text
MaxStamina
CurrentStamina
SprintDrainRate
StaminaRecoveryRate
bCanSprint
```

### ii. Sprint Rules
- [ ] Drain while sprinting.
- [ ] Stop sprint if stamina hits zero.
- [ ] Recover after short delay.

### iii. UI Link
- [ ] Show stamina bar only while sprinting or recovering.
- [ ] Hide when full.

---

# E. INTERACTION SYSTEM

## I. Base Interaction Architecture

### i. Create `AWEInteractableBase`
Variables:

```text
InteractionName
InteractionType
HoldDuration
bCanInteract
bHasBeenUsed
```

Interaction types:

```text
Tap
Hold
StoryLocked
```

### ii. Create `UWEInteractionComponent`
- [ ] Line trace from camera.
- [ ] Detect interactable.
- [ ] Show prompt.
- [ ] Handle tap E.
- [ ] Handle hold E.
- [ ] Fire interaction complete.

### iii. Interaction Prompt UI
- [ ] Small text prompt.
- [ ] Examples:
  - [ ] `Press E to pick up`
  - [ ] `Hold E to collect sample`
  - [ ] `Hold E to repair detector`
  - [ ] `Hold E to open door`

---

## II. Pickup Interactions

### i. Medkit Pickup
- [ ] Tap E.
- [ ] Add medkit count.
- [ ] Play pickup sound.
- [ ] Destroy actor.

### ii. Tech Part Pickup
- [ ] Tap E.
- [ ] Add tech part count.
- [ ] Play metal/electronic pickup sound.
- [ ] Update HUD counter.

### iii. Sample Object
- [ ] Hold E.
- [ ] Play sample collection animation/sound.
- [ ] Add sample count.
- [ ] Mark object used.

---

## III. Story Interactions

### i. Heavy Door
- [ ] Hold E.
- [ ] Play creaking sound.
- [ ] Open slowly.
- [ ] Used for watchtower cabin.

### ii. Detector Repair Point
- [ ] Hold E.
- [ ] Consume tech parts.
- [ ] Change detector state.
- [ ] Trigger malfunction mode.

### iii. Final Scan Trigger
- [ ] Automatic.
- [ ] Player does not manually control it.
- [ ] Camera locks to detector.
- [ ] Final readout appears.
- [ ] Blackout.

---

# F. QUICK-SLOT INVENTORY

## I. Inventory Component

### i. Create `UWEInventoryComponent`
Tracks:

```text
MedkitCount
SampleCount
TechPartCount
CurrentSlot
bHasDetector
bHasSampleKit
```

### ii. Slot Structure
Slots:

```text
Slot 1: Detector
Slot 2: Medkit
Slot 3: Sample Kit
Slot 4: Optional / unused / story item
```

### iii. Input Handling
- [ ] Number keys or scroll wheel.
- [ ] Quick key for detector.
- [ ] Quick key for medkit.
- [ ] Quick key for sample kit.

---

## II. Detector Slot

### i. Equip Detector
- [ ] Show detector UI / mesh.
- [ ] Enable screen readout.
- [ ] Increase detector audio clarity.

### ii. Unequip Detector
- [ ] Hide visual display.
- [ ] Keep pocket beeps active.

---

## III. Medkit Slot

### i. Use Medkit
- [ ] Hold to heal.
- [ ] Player stationary.
- [ ] Consume medkit.
- [ ] Restore health.
- [ ] Reduce radiation corruption slightly.

### ii. Interrupt Healing
- [ ] If player moves, cancel.
- [ ] If dog chase begins, cancel.
- [ ] If player takes damage, optional cancel.

---

## IV. Sample Kit Slot

### i. Equip Sample Kit
- [ ] Optional visual hand animation.
- [ ] Used only near valid sample target.

### ii. Collect Sample
- [ ] Hold E.
- [ ] Increment sample count.
- [ ] Trigger story progress when enough collected.

---

# G. DETECTOR SYSTEM

This is one of the most important systems. The detector is both a gameplay tool and the final narrative weapon. The GDD defines it as pocket beeps while unequipped, a diegetic display when equipped, distance-based readouts, and an 80% malfunction phase with false negatives and glitches.

## I. Detector Component

### i. Create `UWEDetectorComponent`
Variables:

```text
DetectorState
CurrentTarget
ClosestTarget
DistanceToTarget
ReadoutText
BeepInterval
bIsEquipped
bIsMalfunctioning
AccuracyPercentage
```

Detector states:

```text
Working
Broken
RepairedUnreliable
Silent
FinalScan
```

---

## II. Detector Target System

### i. Create `AWEDetectorTarget`
Variables:

```text
TargetType
DetectionRadius
TrueReadout
bIsAlive
bIsStoryCritical
```

Target types:

```text
DeadBody
LivingEntity
Boy
Mother
SampleObject
ROOCInterference
```

### ii. Target Registration
- [ ] Detector finds nearest target by sphere overlap.
- [ ] Ignore targets outside radius.
- [ ] Prioritise story targets when needed.

---

## III. Distance-Based Text Reveal

### i. Define Readout Stages
Based on distance:

```text
Far: random noise
Mid: first character revealed
Closer: first two characters revealed
Near: first three characters revealed
Very close: full readout
```

Examples:

```text
d___
d3__
d3@_
d3@D

@___
@L__
@L!_
@L!v
```

### ii. Create Text Generation Function
Function:

```cpp
FString GenerateDetectorReadout(AWEDetectorTarget* Target, float Distance);
```

### iii. Random Noise Pool
Characters:

```text
@ # ! 3 D L v _ 0 1 x ?
```

### iv. Glitch Flicker
- [ ] Text changes every few frames.
- [ ] Stable characters remain fixed.
- [ ] Unknown characters flicker.

---

## IV. Beep System

### i. Pocket Beeps
- [ ] Active when detector unequipped.
- [ ] Beep frequency increases near target.
- [ ] Volume increases near target.

### ii. Equipped Beeps
- [ ] Louder and clearer.
- [ ] Sync beep with display flicker.

### iii. Malfunction Beeps
- [ ] Stutter.
- [ ] Static pops.
- [ ] Random silence moments.

---

## V. Malfunction Mode

### i. Trigger Malfunction
- [ ] Happens mid-game.
- [ ] Detector breaks.
- [ ] Player scavenges tech parts.
- [ ] Temporary repair activates unreliable mode.

### ii. 80% Accuracy
- [ ] Most readings correct.
- [ ] Sometimes living entities read as dead.
- [ ] Random nonsense strings appear.
- [ ] ROOC increases interference.

### iii. False Negative Logic
- [ ] Alive target may show dead-style readout.
- [ ] Especially useful near the boy.
- [ ] Should foreshadow without spoiling.

### iv. ROOC Interference
- [ ] If player near ROOC:
  - [ ] more glitching,
  - [ ] stronger static,
  - [ ] unstable beeps,
  - [ ] temporary unreadable output.

---

## VI. Final Scan

### i. Trigger Conditions
- [ ] Player enters tower cabin.
- [ ] Player walks near boy.
- [ ] Detector auto-equips or screen appears.
- [ ] Player cannot cancel.

### ii. Final Readout
- [ ] Override malfunction randomness.
- [ ] Force final truth.
- [ ] Lock display.
- [ ] Audio distorts.

### iii. Ending Transition
- [ ] Screen cuts to black.
- [ ] Boy’s distorted line plays.
- [ ] Demo Over text appears.

---

# H. ROOC RADIATION ZONES

## I. ROOC Zone Actor

### i. Create `AWEROOCZone`
Components:

```text
Box/Sphere Collision
Audio Component
VFX Component
Post Process Volume
```

Variables:

```text
DamagePerSecond
CorruptionRate
GeigerIntensity
bIsActive
```

---

## II. Damage Behaviour

### i. Enter Zone
- [ ] Start damage over time.
- [ ] Start Geiger buildup.
- [ ] Start screen distortion.
- [ ] Increase corruption.

### ii. Stay in Zone
- [ ] Apply moderate DOT.
- [ ] Intensify audio.
- [ ] Intensify post-processing.

### iii. Exit Zone
- [ ] Stop HP drain.
- [ ] Slowly reduce corruption.
- [ ] Fade audio down.
- [ ] Fade visual effects.

ROOC zones should apply moderate damage over time, use Geiger-style audio buildup, and show distortion/chromatic visual effects.

---

## III. ROOC Visuals

### i. Ground Tint
- [ ] Yellow-green contaminated patches.
- [ ] Subtle, not cartoonish.

### ii. Heat Shimmer
- [ ] Material distortion.
- [ ] Niagara or post-process based.

### iii. Air Particles
- [ ] Dust motes.
- [ ] Static particles.
- [ ] Very light use.

---

## IV. ROOC Audio

### i. Geiger Counter
- [ ] Low intensity outside.
- [ ] Faster clicking near zone.
- [ ] Harsh clicks inside zone.

### ii. Low-Frequency Rumble
- [ ] Adds dread.
- [ ] Tied to corruption value.

### iii. Audio Muffle
- [ ] Apply when inside zone.
- [ ] Stronger as corruption increases.

---

# I. DEAD DOG ENEMY SYSTEM

The dogs are the only active enemy threat. The intended design is mostly static corpse-like hazards plus one final scripted chase near the watchtower.

## I. Dog Base Class

### i. Create `AWEDogEnemy`
Components:

```text
Skeletal Mesh
Collision
Audio Component
AI Controller
Trigger Sphere
```

States:

```text
Dormant
Triggered
Lunging
Chasing
Attacking
Disabled
```

---

## II. Static Dog Hazard

### i. Dormant State
- [ ] Dog looks dead.
- [ ] No idle animation.
- [ ] No sound.
- [ ] Blends into environment.

### ii. Trigger
- [ ] Player enters around 3m radius.
- [ ] Dog activates.
- [ ] Growl/snap sound.
- [ ] Lunge begins.

### iii. Lunge Attack
- [ ] Move quickly toward player.
- [ ] If collision hits player:
  - [ ] instant kill,
  - [ ] quick collapse,
  - [ ] checkpoint reload.

### iv. Escape
- [ ] If player sprints away beyond safe distance:
  - [ ] dog stops or despawns.
  - [ ] optional: dog collapses again.

---

## III. Final Chase Dogs

### i. Chase Trigger
- [ ] Before watchtower.
- [ ] Detector goes silent.
- [ ] Distant roar plays.
- [ ] Boy sprints far ahead.
- [ ] Dogs spawn behind player.

### ii. Chase Behaviour
- [ ] 2–3 dogs.
- [ ] Linear chase path.
- [ ] No complex flanking.
- [ ] Keep pressure behind player.

### iii. Chase Failure
- [ ] Dog reaches player.
- [ ] Tackle.
- [ ] Fade to black.
- [ ] Reload checkpoint.

### iv. Chase Success
- [ ] Player reaches ladder.
- [ ] Interacts with ladder.
- [ ] Dogs cannot climb.
- [ ] Chase audio cuts.
- [ ] Silence begins.

---

## IV. AI Implementation Options

### i. Simple FSM
Best for this project.

States:

```text
IdleDead
Alert
Lunge
Chase
Attack
Stop
```

### ii. Behaviour Tree
Use only for final chase if needed.

Tasks:

```text
MoveToPlayer
PlayGrowl
AttackPlayer
StopAtLadder
```

### iii. Avoid Overengineering
- [ ] No Monte Carlo Tree Search needed.
- [ ] No patrol system needed.
- [ ] No group tactics needed.
- [ ] No complex perception unless required.

---

# J. BOY COMPANION SYSTEM

The boy is scripted, ghostlike but grounded, and emotionally important. He should jog ahead, move normally, take strange shortcuts, react subtly, and become more unsettling near the end.

## I. Boy Character Class

### i. Create `AWEBoyCompanion`
Components:

```text
Skeletal Mesh
Audio Component
Spline Follower / Path Node Follower
Animation Blueprint
```

States:

```text
Hidden
MeetingPlayer
Leading
WaitingAhead
Pointing
Scared
RunningAhead
InsideCabin
Ending
```

---

## II. Scripted Path System

### i. Create Path Nodes
- [ ] Place path nodes through level.
- [ ] Boy moves between nodes.
- [ ] Each node can trigger animation/dialogue.

### ii. Movement Types

```text
Walk
Jog
Run
StopAndLookBack
Point
Fidget
DisappearAhead
```

### iii. Supernatural Pathing
- [ ] Boy can appear ahead after player turns.
- [ ] Use trigger volumes.
- [ ] Teleport only when player cannot see.
- [ ] Maintain illusion.

---

## III. Boy Animations

### i. Required Animations
- [ ] Idle scared.
- [ ] Walk.
- [ ] Jog.
- [ ] Run.
- [ ] Look back.
- [ ] Point.
- [ ] Flinch.
- [ ] Kneel.
- [ ] Cabin kneeling pose.

### ii. Optional Animations
- [ ] Hand trembling.
- [ ] Pulling player gesture.
- [ ] Looking at tower.
- [ ] Panicked breathing.

---

## IV. Boy Audio

### i. Before Reveal
- [ ] Human voice.
- [ ] Unknown language.
- [ ] Whimpers.
- [ ] Anxious breaths.
- [ ] Tired crying.

### ii. During Chase
- [ ] Distant shouting.
- [ ] Very far ahead.
- [ ] Almost impossible speed.

### iii. Final Blackout
- [ ] Distorted.
- [ ] Static-filled.
- [ ] Double-layered.
- [ ] Sad but slightly angry.

---

## V. Boy Behaviour Events

### i. First Encounter
- [ ] Boy appears scared.
- [ ] Gestures for help.
- [ ] Player says short line.

### ii. Mid Journey
- [ ] Boy looks back.
- [ ] Points to tower.
- [ ] Runs ahead.

### iii. Dog Attack Reaction
- [ ] Boy does not react like a normal child.
- [ ] Sprints unnaturally far ahead.

### iv. Tower Top
- [ ] Boy is not waiting outside.
- [ ] Player finds him inside cabin.

---

# K. NARRATIVE AND STORY TRIGGERS

## I. Story Trigger Actor

### i. Create `AWEStoryTrigger`
Variables:

```text
RequiredStoryPhase
NextStoryPhase
TriggerOnce
DialogueToPlay
CameraEffect
ObjectiveUpdate
```

---

## II. Narrative Beat Breakdown

## I. Mission Start

### i. Spawn Player
- [ ] Player starts in wasteland.
- [ ] Detector works.
- [ ] Objective: collect samples.

### ii. Initial Radio / Text
- [ ] Optional XO line.
- [ ] Keep short.

---

## II. Sample Collection

### i. Dead Body Sample 1
- [ ] Teach detector.
- [ ] Teach hold interaction.
- [ ] Low danger.

### ii. Dead Body Sample 2
- [ ] Add nearby ROOC.
- [ ] Player learns avoidance.

### iii. Dead Body Sample 3
- [ ] Add static dog nearby.
- [ ] Introduce danger.

---

## III. Detector Failure

### i. Failure Trigger
- [ ] After required samples.
- [ ] Detector glitches.
- [ ] Audio stutters.
- [ ] Screen flickers.

### ii. Objective Change
- [ ] Find tech parts.
- [ ] Detector unreliable or broken.

---

## IV. Temporary Repair

### i. Collect Tech Parts
- [ ] Place parts in urban/residential area.
- [ ] Tap E pickup.

### ii. Repair Interaction
- [ ] Hold E.
- [ ] Detector returns.
- [ ] Now 80% accurate.

---

## V. Boy Encounter

### i. Boy Appears
- [ ] Scripted animation.
- [ ] Unknown language.
- [ ] Scared gesture.

### ii. Player Response
- [ ] Short English line:
  - [ ] “Where’s your mother?”
  - [ ] “Stay close.”
  - [ ] “Slow down.”

### iii. Objective Update
- [ ] Follow the boy.

---

## VI. Journey With Boy

### i. Boy Leads
- [ ] Moves through farmland edge.
- [ ] Points toward watchtower.

### ii. Detector Suspicion
- [ ] Occasional false dead readings.
- [ ] Do not overuse.

### iii. ROOC / Tunnel Sequence
- [ ] Add tension.
- [ ] Boy moves oddly through danger.

---

## VII. Final Chase

### i. Detector Silence
- [ ] Device stops beeping.
- [ ] Sudden absence of audio.

### ii. Distant Roar
- [ ] Dogs begin chase.

### iii. Boy Runs Ahead
- [ ] Unnaturally fast.
- [ ] Does not look back.

### iv. Player Escapes
- [ ] Reach ladder.
- [ ] Climb tower.

---

## VIII. Tower Ascent

### i. Ladder Interaction
- [ ] Hold E / climb.
- [ ] Dogs stop below.

### ii. Silence
- [ ] Remove chase music.
- [ ] Reduce ambience.
- [ ] Add eerie wind.

---

## IX. XO Warning

### i. Radio Trigger
- [ ] XO contacts player.
- [ ] Voice hesitant, confused, scared.

### ii. Warning Line
- [ ] “Do not enter.”
- [ ] Static dropouts.
- [ ] Signal breaks.

---

## X. Cabin Reveal

### i. Open Cabin Door
- [ ] Hold E.
- [ ] Door creaks.
- [ ] Camera slows.

### ii. Mother Reveal
- [ ] Shadowed irradiated body.
- [ ] Boy kneeling.

### iii. Player Walks Forward
- [ ] Trigger final scan.

---

## XI. Final Scan

### i. Detector Auto-Activates
- [ ] Screen appears.
- [ ] Readout glitches violently.
- [ ] Final truth displayed.

### ii. Blackout
- [ ] Instant black screen.
- [ ] No jumpscare.

### iii. Final Voice Line
- [ ] “Why did you not help me? My mother was waiting.”

### iv. Demo Over
- [ ] Music begins.
- [ ] Text appears.

---

# L. LEVEL DESIGN

The world is a 200–250m, mid-density, linear S-shaped level with urban-collapse, industrial, and farmland pockets. The required zones are main ruined street, collapsed residential block, dead farmland edge, short underground tunnel, and open ROOC courtyard.

## I. Blockout Stage

### i. Create Greybox Map
- [ ] Use simple cubes.
- [ ] No detail.
- [ ] Focus on player path.

### ii. Define Main Route
Route:

```text
Start Area
↓
Main Ruined Street
↓
Collapsed Residential Block
↓
Detector Repair Area
↓
Boy Encounter
↓
Dead Farmland Edge
↓
Short Tunnel
↓
ROOC Courtyard
↓
Watchtower
↓
Cabin Ending
```

### iii. Add Mild Branching
- [ ] Small side paths for supplies.
- [ ] No major open world.
- [ ] All paths reconnect.

---

## II. Zone 1: Main Ruined Street

### i. Purpose
- [ ] Teach movement.
- [ ] Teach detector.
- [ ] Establish atmosphere.

### ii. Required Elements
- [ ] Broken road.
- [ ] Burnt cars.
- [ ] Rubble.
- [ ] First dead body.
- [ ] First sample.
- [ ] Distant watchtower maybe barely visible.

### iii. Gameplay
- [ ] Simple navigation.
- [ ] No dog yet.
- [ ] Light ROOC warning.

---

## III. Zone 2: Collapsed Residential Block

### i. Purpose
- [ ] Sample collection.
- [ ] First tension increase.
- [ ] Introduce close spaces.

### ii. Required Elements
- [ ] Destroyed houses.
- [ ] Burnt interiors.
- [ ] Dead bodies.
- [ ] Tech parts.
- [ ] Optional medkit.

### iii. Gameplay
- [ ] Hold E sample collection.
- [ ] ROOC near one body.
- [ ] First static dog hazard.

---

## IV. Zone 3: Detector Repair Area

### i. Purpose
- [ ] Force player to gather tech parts.
- [ ] Transition into unreliable detector phase.

### ii. Required Elements
- [ ] Broken electronics.
- [ ] Abandoned repair table.
- [ ] Tech pickups.
- [ ] Repair interaction spot.

### iii. Gameplay
- [ ] Detector breaks.
- [ ] Player finds enough parts.
- [ ] Repair turns on malfunction mode.

---

## V. Zone 4: Boy Encounter

### i. Purpose
- [ ] Shift objective from mission to emotional rescue.

### ii. Required Elements
- [ ] Open but focused area.
- [ ] Boy appears ahead.
- [ ] Clear path toward tower.

### iii. Gameplay
- [ ] Light scripted sequence.
- [ ] Short dialogue.
- [ ] New objective: follow boy.

---

## VI. Zone 5: Dead Farmland Edge

### i. Purpose
- [ ] Atmosphere.
- [ ] Loneliness.
- [ ] Build dread.

### ii. Required Elements
- [ ] Dead crops.
- [ ] Broken fence.
- [ ] Distant tower view.
- [ ] Wind audio.
- [ ] Maybe one dog corpse.

### iii. Gameplay
- [ ] Boy runs ahead.
- [ ] Detector false reading possible.
- [ ] Minimal combat.

---

## VII. Zone 6: Short Underground Tunnel

### i. Purpose
- [ ] Claustrophobic transition.
- [ ] Audio tension.

### ii. Required Elements
- [ ] Sewer / drainage tunnel.
- [ ] Dripping water.
- [ ] Echo.
- [ ] Low light.
- [ ] Exit toward courtyard.

### iii. Gameplay
- [ ] Crouch or tight movement.
- [ ] ROOC interference optional.
- [ ] No complex navigation.

---

## VIII. Zone 7: Open ROOC Courtyard

### i. Purpose
- [ ] Final hazard before tower.
- [ ] Strong visual/audio radiation moment.

### ii. Required Elements
- [ ] Open space.
- [ ] ROOC burst zone.
- [ ] Distortion.
- [ ] Watchtower clearly visible.
- [ ] Dog chase setup.

### iii. Gameplay
- [ ] Avoid radiation.
- [ ] Detector goes silent.
- [ ] Dogs begin chase.

---

## IX. Zone 8: Watchtower

### i. Purpose
- [ ] Escape chase.
- [ ] Begin final sequence.

### ii. Required Elements
- [ ] Ladder.
- [ ] Platform.
- [ ] Cabin.
- [ ] Door.
- [ ] Silence.

### iii. Gameplay
- [ ] Climb ladder.
- [ ] Trigger XO warning.
- [ ] Open cabin.

---

# M. UI AND HUD

## I. Main HUD

### i. Health Bar
- [ ] Thin bottom-center bar.
- [ ] Visible but minimal.

### ii. Stamina Bar
- [ ] Appears when sprinting.
- [ ] Fades when full.

### iii. Inventory Slots
- [ ] Bottom corner.
- [ ] Detector, medkit, sample kit.
- [ ] Simple icons.

### iv. Counters
- [ ] Samples collected.
- [ ] Tech parts collected.

---

## II. Detector UI

### i. Pocket Mode
- [ ] No screen.
- [ ] Audio only.

### ii. Equipped Mode
- [ ] Lower-right diegetic display.
- [ ] Four-character readout.
- [ ] Flicker/glitch.

### iii. Malfunction UI
- [ ] Heavier flicker.
- [ ] Static overlay.
- [ ] Random symbols.

### iv. Final Scan UI
- [ ] Locks screen.
- [ ] Forces final readout.
- [ ] Cuts to black.

---

## III. Interaction UI

### i. Basic Prompt
- [ ] Small centre/bottom text.
- [ ] `Press E`
- [ ] `Hold E`

### ii. Hold Progress
- [ ] Circular or horizontal progress bar.
- [ ] Used for:
  - [ ] sample,
  - [ ] repair,
  - [ ] heal,
  - [ ] heavy door.

---

## IV. Objective UI

### i. Minimal Objective Text
Examples:

```text
Collect samples.
Find parts for the detector.
Follow the boy.
Reach the watchtower.
```

### ii. No Minimap
- [ ] Avoid scope creep.
- [ ] Use environmental pathing and audio.

---

# N. ART AND ENVIRONMENT ASSETS

## I. Asset List Planning

### i. Urban Assets
- [ ] Broken road pieces.
- [ ] Burnt cars.
- [ ] Collapsed walls.
- [ ] Debris piles.
- [ ] Street signs.
- [ ] Broken lamps.
- [ ] Ruined shop fronts.

### ii. Residential Assets
- [ ] Broken doors.
- [ ] Burnt furniture.
- [ ] Damaged walls.
- [ ] Broken windows.
- [ ] Beds/tables/chairs.
- [ ] Body props.

### iii. Farmland Assets
- [ ] Dead crops.
- [ ] Broken fences.
- [ ] Dry soil.
- [ ] Barn fragments.
- [ ] Farm tools.

### iv. Tunnel Assets
- [ ] Concrete tunnel pieces.
- [ ] Pipes.
- [ ] Water puddles.
- [ ] Grates.
- [ ] Cables.

### v. Watchtower Assets
- [ ] Tower structure.
- [ ] Ladder.
- [ ] Platform.
- [ ] Cabin.
- [ ] Cabin door.
- [ ] Mother body silhouette.

---

## II. Character Assets

### i. Player
- [ ] First-person arms.
- [ ] Gloves/suit.
- [ ] Detector holding pose.
- [ ] Medkit use pose.
- [ ] Sample collection pose.

### ii. Boy
- [ ] Teenage boy model.
- [ ] Dirty clothes.
- [ ] Scared face.
- [ ] Animations listed earlier.

### iii. Dogs
- [ ] Irradiated dog model.
- [ ] Dead pose.
- [ ] Lunge animation.
- [ ] Chase run animation.
- [ ] Attack animation.

### iv. Mother
- [ ] Shadowed body.
- [ ] Should be disturbing but not overly explicit.
- [ ] Mostly silhouette.

---

## III. Props

### i. Detector
- [ ] Handheld device mesh.
- [ ] Screen material.
- [ ] Buttons.
- [ ] Glitch display.

### ii. Sample Kit
- [ ] Tube / scanner / container.

### iii. Tech Parts
- [ ] Scrap electronics.
- [ ] Batteries.
- [ ] Circuit boards.
- [ ] Wires.

### iv. Medkit
- [ ] Small medical pouch.
- [ ] Anti-rad injector optional.

---

# O. MATERIALS, SHADERS, AND VFX

## I. Global Visual Style

### i. Overcast Lighting
- [ ] Grey sky.
- [ ] Soft shadows.
- [ ] Low saturation.

### ii. Fog
- [ ] Atmospheric only.
- [ ] Not heavy enough to confuse players.
- [ ] Supports mood.

### iii. Post-Process
- [ ] Slight film grain.
- [ ] Subtle vignette.
- [ ] Muted contrast.
- [ ] Low saturation.

---

## II. ROOC Shader/VFX

### i. Ground Contamination Material
- [ ] Yellow-green tint.
- [ ] Pulsing emissive.
- [ ] Subtle noise.

### ii. Heat Shimmer
- [ ] Distortion material.
- [ ] Wavy air effect.

### iii. Player Screen Distortion
- [ ] Post-process material.
- [ ] Chromatic aberration.
- [ ] Desaturation.

---

## III. Detector Screen Material

### i. Text Display
- [ ] Use UMG widget or material render target.
- [ ] Four-character text.
- [ ] Flicker.

### ii. Glitch Effect
- [ ] Random opacity.
- [ ] Scanlines.
- [ ] Distortion.

### iii. Final Scan Effect
- [ ] Strong glitch.
- [ ] White flash or hard cut to black.

---

## IV. Environmental VFX

### i. Dust
- [ ] Light particles.
- [ ] Wind-driven.

### ii. Smoke
- [ ] Distant smoke columns.
- [ ] Helps navigation.

### iii. Sparks
- [ ] Near broken electronics.
- [ ] Optional.

---

# P. AUDIO PRODUCTION

The audio plan is central: mostly natural ambience, detector beeps, ROOC rumble, realistic dog sounds, XO radio static, and boy vocal emotion.

## I. Ambience

### i. Base Wasteland Ambience
- [ ] Wind.
- [ ] Distant metal creaks.
- [ ] Loose wires.
- [ ] Far structural groans.

### ii. Urban Area Ambience
- [ ] Distant rubble shifts.
- [ ] Metal signs moving.
- [ ] Hollow building wind.

### iii. Farmland Ambience
- [ ] More silence.
- [ ] Occasional distant crow.
- [ ] Mournful dog howl.

### iv. Tunnel Ambience
- [ ] Drips.
- [ ] Echoes.
- [ ] Low hum.

---

## II. Detector Audio

### i. Normal Beep
- [ ] Clean digital beep.
- [ ] Frequency tied to distance.

### ii. Malfunction Beep
- [ ] Stutters.
- [ ] Static.
- [ ] Pitch instability.

### iii. Silence Moment
- [ ] Before final chase.
- [ ] Very important.

---

## III. ROOC Audio

### i. Geiger Clicking
- [ ] Ramps up near ROOC.

### ii. Low Rumble
- [ ] Builds dread.

### iii. Inside-Zone Distortion
- [ ] Muffled world audio.
- [ ] Static layer.

---

## IV. Dog Audio

### i. Dormant Dogs
- [ ] No audio.

### ii. Triggered Dog
- [ ] Sudden growl.
- [ ] Scrape/claw sound.
- [ ] Lunge snarl.

### iii. Final Chase
- [ ] Multiple snarls.
- [ ] Heavy breathing.
- [ ] Percussion layer.

---

## V. Voice Audio

### i. Player Lines
Few short lines only:

```text
Stay close.
Where’s your mother?
Slow down.
Don’t run ahead.
```

### ii. Boy Lines
- [ ] Unknown language.
- [ ] Emotional.
- [ ] Human before reveal.
- [ ] Distorted after reveal.

### iii. XO Lines
- [ ] Radio filtered.
- [ ] Hesitant.
- [ ] Scared.
- [ ] Signal dropouts.

---

## VI. Final Music

### i. No Heavy Music During Gameplay
- [ ] Keep gameplay mostly ambience.

### ii. Ending Track
- [ ] Starts after blackout.
- [ ] Somber.
- [ ] Emotional.
- [ ] Continues into Demo Over screen.

---

# Q. ANIMATION

## I. First-Person Animations

### i. Detector
- [ ] Pull out detector.
- [ ] Put away detector.
- [ ] Idle hold.
- [ ] Final scan hold.

### ii. Sample Collection
- [ ] Hand reaches down.
- [ ] Sample tool used.
- [ ] Container closes.

### iii. Medkit
- [ ] Hold medkit.
- [ ] Inject / bandage.
- [ ] Finish.

### iv. Door
- [ ] Push heavy door.
- [ ] Small hand motion.

### v. Ladder
- [ ] Basic climbing motion or camera-only movement.

---

## II. Boy Animations

### i. Movement
- [ ] Walk.
- [ ] Jog.
- [ ] Run.
- [ ] Stop.

### ii. Emotional
- [ ] Scared idle.
- [ ] Look back.
- [ ] Point.
- [ ] Flinch.
- [ ] Panic gesture.

### iii. Ending
- [ ] Kneeling by mother.
- [ ] Still pose.
- [ ] Optional small head movement.

---

## III. Dog Animations

### i. Static Pose
- [ ] Dead / corpse pose.

### ii. Lunge
- [ ] Sudden get-up.
- [ ] Leap forward.

### iii. Chase
- [ ] Fast run cycle.

### iv. Attack
- [ ] Tackle / bite camera.

---

# R. GAMEPLAY OBJECTIVES

## I. Objective System

### i. Create Objective Data

```text
ObjectiveID
ObjectiveText
RequiredCount
CurrentCount
NextObjective
```

### ii. Objective Updates
- [ ] Update on pickup.
- [ ] Update on trigger.
- [ ] Update on story beat.

---

## II. Objective List

### i. Objective 1
`Collect samples from the dead.`

Subtasks:
- [ ] collect sample 1,
- [ ] collect sample 2,
- [ ] collect sample 3.

### ii. Objective 2
`Find parts to repair the detector.`

Subtasks:
- [ ] collect tech part 1,
- [ ] collect tech part 2,
- [ ] repair detector.

### iii. Objective 3
`Follow the boy.`

Subtasks:
- [ ] reach farmland,
- [ ] pass tunnel,
- [ ] reach courtyard.

### iv. Objective 4
`Reach the watchtower.`

Subtasks:
- [ ] survive chase,
- [ ] climb ladder.

### v. Objective 5
`Enter the cabin.`

Subtasks:
- [ ] listen to XO warning,
- [ ] open door,
- [ ] approach boy.

---

# S. LEVEL SCRIPTING

## I. Trigger Volumes

### i. Area Entry Triggers
- [ ] Ruined street trigger.
- [ ] Residential trigger.
- [ ] Farmland trigger.
- [ ] Tunnel trigger.
- [ ] Courtyard trigger.
- [ ] Tower trigger.

### ii. Story Triggers
- [ ] Detector break.
- [ ] Boy appear.
- [ ] Dog chase start.
- [ ] XO warning.
- [ ] Final scan.

### iii. Audio Triggers
- [ ] Start ambience layer.
- [ ] Change ambience layer.
- [ ] Trigger boy line.
- [ ] Trigger dog roar.
- [ ] Trigger radio.

---

## II. Sequence Events

### i. Detector Breakdown Sequence
- [ ] Disable detector.
- [ ] Play glitch.
- [ ] Camera dip.
- [ ] Objective update.

### ii. Boy Meeting Sequence
- [ ] Boy appears.
- [ ] Boy speaks.
- [ ] Player line.
- [ ] Boy points/runs.

### iii. Final Chase Sequence
- [ ] Detector silence.
- [ ] Roar.
- [ ] Dogs spawn.
- [ ] Music/percussion begins.
- [ ] Boy runs ahead.

### iv. Tower Sequence
- [ ] Player climbs ladder.
- [ ] Chase stops.
- [ ] Silence.
- [ ] XO call.

### v. Ending Sequence
- [ ] Door open.
- [ ] Boy/mother reveal.
- [ ] Final scan.
- [ ] Blackout.
- [ ] Final line.
- [ ] Demo Over.

---

# T. UNREAL C++ IMPLEMENTATION ORDER

This is the order I would actually build it in.

## I. Phase 1: Technical Prototype

### i. Player Movement
- [ ] Walk.
- [ ] Look.
- [ ] Sprint.
- [ ] Crouch.
- [ ] Basic camera.

### ii. Interaction System
- [ ] Line trace.
- [ ] Tap E.
- [ ] Hold E.
- [ ] Prompt UI.

### iii. Health System
- [ ] HP.
- [ ] Damage.
- [ ] Heal.
- [ ] Death fade.

### iv. ROOC Prototype
- [ ] Collision zone.
- [ ] DOT.
- [ ] Screen effect placeholder.
- [ ] Geiger placeholder.

### v. Detector Prototype
- [ ] Detect target distance.
- [ ] Beep frequency.
- [ ] Text readout.

---

## II. Phase 2: Vertical Slice

Build one small complete section:

```text
Ruined street → sample → ROOC → detector target → dog hazard → checkpoint
```

### i. Add One Sample
- [ ] Detector finds it.
- [ ] Hold E collects it.

### ii. Add One ROOC Zone
- [ ] Damages player.
- [ ] Visual/audio feedback.

### iii. Add One Static Dog
- [ ] Looks dead.
- [ ] Triggers when close.
- [ ] Can kill player.

### iv. Add One Repair Pickup
- [ ] Tech part.
- [ ] Counter updates.

### v. Test Loop
- [ ] Can player understand what to do?
- [ ] Is detector readable?
- [ ] Is ROOC avoidable?
- [ ] Is dog too cheap/unfair?

---

## III. Phase 3: Full Level Blockout

### i. Build All Zones in Greybox
- [ ] Main street.
- [ ] Residential.
- [ ] Farmland.
- [ ] Tunnel.
- [ ] Courtyard.
- [ ] Watchtower.

### ii. Place Objectives
- [ ] Samples.
- [ ] Tech parts.
- [ ] Medkits.
- [ ] Detector targets.

### iii. Place Hazards
- [ ] ROOC zones.
- [ ] Static dogs.
- [ ] Final chase path.

### iv. Add Checkpoints
- [ ] Before each major section.

---

## IV. Phase 4: Core Story Implementation

### i. Story State Machine
- [ ] Define all story phases.
- [ ] Trigger phase transitions.

### ii. Boy Path System
- [ ] Add path nodes.
- [ ] Boy moves through level.
- [ ] Boy disappears/reappears when scripted.

### iii. Dialogue Triggers
- [ ] Player lines.
- [ ] Boy lines.
- [ ] XO warning.

### iv. Ending Sequence
- [ ] Cabin.
- [ ] Final scan.
- [ ] Blackout.
- [ ] Demo Over.

---

## V. Phase 5: Art Pass

### i. Replace Greybox
- [ ] Add real meshes.
- [ ] Add ruined buildings.
- [ ] Add props.
- [ ] Add debris.

### ii. Lighting Pass
- [ ] Overcast.
- [ ] Fog.
- [ ] Post-process.

### iii. ROOC Visual Pass
- [ ] Ground tint.
- [ ] Heat shimmer.
- [ ] Distortion.

### iv. Detector Visual Pass
- [ ] Proper model.
- [ ] Screen.
- [ ] Glitch display.

---

## VI. Phase 6: Audio Pass

### i. Add Ambience
- [ ] Area-specific ambience.
- [ ] Dynamic layers.

### ii. Add Detector Audio
- [ ] Beeps.
- [ ] Glitches.
- [ ] Static.

### iii. Add ROOC Audio
- [ ] Geiger.
- [ ] Rumble.
- [ ] Muffle.

### iv. Add Character Audio
- [ ] Boy.
- [ ] Player.
- [ ] XO.
- [ ] Dogs.

---

## VII. Phase 7: Polish

### i. Camera Polish
- [ ] Head bob.
- [ ] Sway.
- [ ] Damage shake.
- [ ] Story camera locks.

### ii. UI Polish
- [ ] Health.
- [ ] Stamina.
- [ ] Inventory.
- [ ] Prompts.
- [ ] Detector UI.

### iii. Gameplay Balance
- [ ] Sprint stamina.
- [ ] Dog trigger radius.
- [ ] ROOC damage.
- [ ] Medkit placement.
- [ ] Sample count.

### iv. Pacing
- [ ] Make sure 10–15 minutes.
- [ ] Remove boring walking.
- [ ] Add tension peaks.

---

## VIII. Phase 8: Testing and Exhibition Build

### i. Playtest
- [ ] Can new players understand controls?
- [ ] Do they know where to go?
- [ ] Is detector readable?
- [ ] Is ending understandable?
- [ ] Are dogs unfair?
- [ ] Is ROOC obvious?

### ii. Fix Confusion
- [ ] Add environmental pathing.
- [ ] Add subtle objective text.
- [ ] Adjust lighting.
- [ ] Adjust audio cues.

### iii. Optimisation
- [ ] LODs.
- [ ] Nanite where useful.
- [ ] Reduce expensive fog/VFX.
- [ ] Check FPS.

### iv. Final Build
- [ ] Package Windows build.
- [ ] Test on exhibition PC.
- [ ] Add restart button.
- [ ] Add quit button.
- [ ] Add volume settings if possible.

---

# U. RECOMMENDED TEAM TASK DIVISION

## I. Programmer 1: Core Player Systems
- [ ] Player movement.
- [ ] Sprint/stamina.
- [ ] Crouch.
- [ ] Vault.
- [ ] Ladder.
- [ ] Health.
- [ ] Death/reload.

## II. Programmer 2: Interaction + Inventory
- [ ] Interaction component.
- [ ] Pickups.
- [ ] Hold interactions.
- [ ] Quick slots.
- [ ] Medkit.
- [ ] Sample collection.

## III. Programmer 3: Detector + ROOC
- [ ] Detector target system.
- [ ] Beep scaling.
- [ ] Readout generation.
- [ ] Malfunction logic.
- [ ] ROOC zones.
- [ ] Post-process triggers.

## IV. Programmer 4: AI + Story
- [ ] Dogs.
- [ ] Boy path system.
- [ ] Story triggers.
- [ ] Final chase.
- [ ] Ending sequence.

## V. Level Designer
- [ ] Greybox.
- [ ] Zone layout.
- [ ] Environmental pathing.
- [ ] Item placement.
- [ ] Hazard placement.
- [ ] Watchtower sequence.

## VI. Environment Artist
- [ ] Ruined street.
- [ ] Residential block.
- [ ] Farmland.
- [ ] Tunnel.
- [ ] Watchtower.
- [ ] Props/debris.

## VII. Character Artist / Animator
- [ ] Boy.
- [ ] Dogs.
- [ ] First-person hands.
- [ ] Mother body.
- [ ] Basic animations.

## VIII. Audio Designer
- [ ] Ambience.
- [ ] Detector beeps.
- [ ] ROOC sounds.
- [ ] Dog sounds.
- [ ] Boy voice processing.
- [ ] XO radio.
- [ ] Ending music.

## IX. UI/VFX Person
- [ ] HUD.
- [ ] Detector screen.
- [ ] Interaction prompts.
- [ ] ROOC VFX.
- [ ] Glitch effects.
- [ ] Ending screen.

---

# V. ABSOLUTE MVP VERSION

This is the smallest possible playable version:

## I. One Map
- [ ] Linear wasteland path.
- [ ] Greybox only.

## II. Player
- [ ] Walk.
- [ ] Sprint.
- [ ] Interact.
- [ ] Health.

## III. Detector
- [ ] Beeps near targets.
- [ ] Shows d3@D / @L!v.
- [ ] Simple malfunction.

## IV. Objectives
- [ ] Collect 2 samples.
- [ ] Pick 2 tech parts.
- [ ] Repair detector.
- [ ] Follow boy.
- [ ] Reach tower.

## V. Hazards
- [ ] 1 ROOC zone.
- [ ] 1 static dog.
- [ ] 1 final chase dog.

## VI. Story
- [ ] Boy appears.
- [ ] Tower reached.
- [ ] XO warning.
- [ ] Final scan.
- [ ] Blackout ending.

That is the version you should build first before adding polish.

---

# W. BEST DEVELOPMENT ORDER

Do **not** start with art. Start with gameplay proof.

```text
1. Player controller
2. Interaction system
3. Detector prototype
4. ROOC prototype
5. Health/death/checkpoint
6. Static dog prototype
7. Greybox level
8. Sample/tech/medkit loop
9. Boy path prototype
10. Final chase prototype
11. Watchtower ending prototype
12. UI polish
13. Audio pass
14. Art pass
15. Lighting/fog
16. Playtesting
17. Optimisation
18. Final build
```

The main rule: **get the full game playable ugly first**. Once the entire loop works from start to ending, then make it beautiful.
