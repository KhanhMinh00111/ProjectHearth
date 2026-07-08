# ROUTINE SYSTEM

Document ID: SYS-005

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- TimeSystem
- ScheduleSystem
- TaskSystem
- BehaviorSystem

Related Documents:
- PlayerSystem
- NPCSystem

---

# PURPOSE

The Routine System is responsible for organizing Tasks into repeatable daily routines.

A Routine defines a repeatable plan that can be executed across multiple in-game days.

The Routine System sits above the Schedule System by providing reusable schedule templates.

The Schedule System executes a Routine.

The Behavior System executes the Tasks.

---

# RESPONSIBILITIES

The Routine System is responsible for:

- Managing routine templates.
- Assigning routines to characters.
- Activating the correct routine each day.
- Supporting routine editing.
- Supporting routine persistence.
- Generating daily schedules from routines.

---

# NON-RESPONSIBILITIES

The Routine System never:

- Executes Tasks.
- Moves characters.
- Advances time.
- Makes gameplay decisions.
- Handles pathfinding.
- Performs interactions.

---

# DESIGN PHILOSOPHY

A Routine is a reusable template.

Changing a Routine should automatically affect future days without modifying past history.

The system should encourage planning instead of repetitive editing.

---

# ROUTINE MODEL

Each Routine contains:

- Routine ID
- Name
- Description
- Enabled
- Priority
- Repeat Rule
- Schedule Entries

A Routine does not contain runtime state.

---

# ROUTINE TYPES

Version 1.0 supports:

Daily Routine

Future versions may support:

Weekday Routine

Weekend Routine

Festival Routine

Seasonal Routine

Weather Routine

Emergency Routine

Profession Routine

These are outside Version 1.0.

---

# DAILY GENERATION

At the beginning of each day:

Routine

↓

Generate Schedule

↓

Schedule Validation

↓

Schedule Activation

↓

Task Execution

Only the generated Schedule is executed.

The original Routine remains unchanged.

---

# ROUTINE ACTIVATION

Only one Routine may be active for the player during a day.

Routine switching occurs only at the beginning of a new day.

Version 1.0 does not support switching routines during the day.

---

# ROUTINE EDITING

The player may:

- Create a Routine.
- Rename a Routine.
- Delete a Routine.
- Duplicate a Routine.
- Enable or disable a Routine.
- Edit schedule entries.

Changes apply starting from the next in-game day.

---

# ROUTINE VALIDATION

Before activation, every Routine must be validated.

Validation checks include:

- Duplicate entries.
- Invalid time ranges.
- Missing Tasks.
- Invalid priorities.
- Circular dependencies.

Invalid Routines must never be activated.

---

# ROUTINE CONFLICTS

If multiple entries overlap:

Priority determines execution order.

If priorities are identical:

Earlier entry takes precedence.

The generated Schedule must always be deterministic.

---

# PLAYER EXPERIENCE

Routine editing should be:

- Simple
- Visual
- Predictable
- Easy to understand

Players should feel like they are planning a daily lifestyle rather than programming a machine.

---

# PUBLIC API

The Routine System exposes:

CreateRoutine()

DeleteRoutine()

DuplicateRoutine()

RenameRoutine()

EnableRoutine()

DisableRoutine()

AssignRoutine()

GenerateSchedule()

ValidateRoutine()

GetActiveRoutine()

GetAvailableRoutines()

---

# EVENTS

The Routine System publishes:

OnRoutineCreated

OnRoutineDeleted

OnRoutineUpdated

OnRoutineAssigned

OnRoutineActivated

OnRoutineValidationFailed

OnScheduleGenerated

Other systems subscribe to these events.

---

# DATA MODEL

Each Routine stores:

Routine ID

Name

Description

Enabled

Priority

Repeat Rule

Schedule Entries

Version

No runtime execution state is stored.

---

# SAVE DATA

Persist:

All Routine definitions

Assigned Routine

Enabled status

Routine order

Version number

Generated Schedules are not saved.

Schedules are regenerated after loading.

---

# ERROR HANDLING

If validation fails:

- Reject activation.
- Preserve previous Routine.
- Report validation errors.
- Never corrupt save data.

---

# PERFORMANCE

Routine generation occurs:

- Once at the beginning of each day.
- When the player edits a Routine.

Routine generation must never occur every frame.

---

# FUTURE EXTENSIONS

Potential future features:

- Multiple characters.
- NPC routines.
- Seasonal routine packs.
- Dynamic routine recommendations.
- AI-generated routines.
- Shared community templates.

These features are outside Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- A Routine is a reusable template.
- A Schedule is generated from a Routine.
- A Routine is never executed directly.
- Editing a Routine never changes today's Schedule.
- Runtime state is separated from Routine definitions.
- Validation always occurs before activation.

---

# ACCEPTANCE CRITERIA

The Routine System is complete when:

- Players can create and edit routines.
- Daily schedules are generated correctly.
- Validation prevents invalid routines.
- Saving and loading preserve routines.
- Future days reflect routine changes.
- Current-day execution is never modified by editing.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT