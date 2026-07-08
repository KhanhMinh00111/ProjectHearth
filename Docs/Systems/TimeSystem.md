# TIME SYSTEM

Document ID: SYS-001

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- GameVision
- CoreGameplay

Related Documents:
- ScheduleSystem
- PlayerSystem
- FarmSystem
- CropSystem
- NPCSystem
- SaveSystem

---

# PURPOSE

The Time System is the global simulation clock for Project Hearth.

It provides a deterministic timeline used by every gameplay system.

The Time System is the only authority responsible for simulation time.

No other system may maintain its own gameplay clock.

---

# RESPONSIBILITIES

The Time System is responsible for:

- Tracking in-game time.
- Tracking current day.
- Tracking current season.
- Tracking current year.
- Managing simulation speed.
- Broadcasting time events.
- Pausing and resuming simulation.
- Providing deterministic timestamps.

---

# NON-RESPONSIBILITIES

The Time System does NOT:

- Grow crops.
- Execute schedules.
- Move NPCs.
- Consume player energy.
- Save the game.
- Trigger quests.

It only reports time progression.

---

# TIME MODEL

Time is divided into:

Year

↓

Season

↓

Day

↓

Hour

↓

Minute

No seconds exist in gameplay logic.

---

# VERSION 1.0 CONSTANTS

Initial Season

Spring

Number of Seasons

1

Days Per Season

28

Hours Per Day

24

Minutes Per Hour

60

Future versions may add additional seasons.

---

# REAL TIME CONVERSION

Default simulation speed:

15 real minutes

=

1 in-game day

Simulation speed is configurable.

Available presets:

Relaxed

20 min/day

Balanced

15 min/day

Fast

10 min/day

Advanced users may choose:

0.5×

1×

2×

4×

Simulation speed affects only gameplay time.

Rendering and physics remain independent.

---

# GAME STATES

The Time System supports:

Running

Paused

Sleeping

Loading

Only one state may be active at any time.

---

# DAILY FLOW

A normal day follows:

06:00 Wake Up

↓

Morning Tasks

↓

Day Activities

↓

Evening

↓

22:00 Return Home

↓

Sleep

↓

Next Day

Time does not advance while loading.

---

# PUBLIC API

The Time System exposes:

- Current Year
- Current Season
- Current Day
- Current Hour
- Current Minute
- Current Game Speed
- IsPaused

Supported operations:

- Pause()
- Resume()
- SetGameSpeed()
- SleepUntilNextDay()
- GetCurrentTime()
- GetTimestamp()

---

# EVENTS

The Time System publishes:

OnMinuteChanged

OnHourChanged

OnDayStarted

OnDayEnded

OnSeasonChanged

OnYearChanged

OnGamePaused

OnGameResumed

OnGameSpeedChanged

Systems subscribe to these events.

The Time System never directly invokes gameplay logic.

---

# DATA MODEL

Runtime data includes:

Current Year

Current Season

Current Day

Current Hour

Current Minute

Current Simulation Speed

Pause State

---

# SAVE DATA

The following values must be saved:

Current Year

Current Season

Current Day

Current Hour

Current Minute

Simulation Speed

---

# CONFIGURATION

All configurable values must be stored externally.

Examples:

Minutes per day

Wake-up time

Sleep time

Available speed presets

Never hardcode gameplay timing.

---

# ERROR HANDLING

Invalid time values must never occur.

If invalid values are detected:

- Clamp where safe.
- Log diagnostic information.
- Prevent simulation corruption.

---

# PERFORMANCE

The Time System updates once per frame.

Minute events should only fire when the in-game minute changes.

Avoid unnecessary allocations.

---

# FUTURE EXTENSIONS

Planned future support:

- Multiple seasons.
- Festivals.
- Weather.
- Dynamic daylight.
- Time modifiers.
- Calendar events.

Version 1.0 should not implement these systems.

---

# INVARIANTS

The following statements must always remain true:

- There is exactly one gameplay clock.
- Time always moves forward.
- Simulation speed never changes gameplay rules.
- Every system reads time from the Time System.
- No gameplay system owns its own clock.
- Save data restores the exact simulation time.

---

# ACCEPTANCE CRITERIA

The Time System is complete when:

- Time advances correctly.
- Pause works.
- Resume works.
- Speed scaling works.
- Sleep advances to the next day.
- Events are published correctly.
- Save/Load restores time accurately.
- Other systems can subscribe without modification.

---

# CHANGE POLICY

Changes require:

- Gameplay Review
- Human Approval

---

# END OF DOCUMENT