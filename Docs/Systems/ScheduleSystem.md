# SCHEDULE SYSTEM

Document ID: SYS-002

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- TimeSystem
- PlayerSystem

Related Documents:
- TaskSystem
- RoutineSystem
- BehaviorSystem
- FarmSystem
- NPCSystem

---

# PURPOSE

The Schedule System is responsible for determining what the player character intends to do throughout the day.

It does not perform actions.

It only decides which task should currently be active.

Task execution is handled by the Behavior System.

---

# RESPONSIBILITIES

The Schedule System is responsible for:

- Managing daily schedules.
- Selecting the current scheduled task.
- Activating tasks based on time.
- Tracking schedule progress.
- Handling skipped tasks.
- Supporting schedule editing.
- Providing the active task to other systems.

---

# NON-RESPONSIBILITIES

The Schedule System never:

- Moves the player.
- Waters crops.
- Plants seeds.
- Harvests crops.
- Talks to NPCs.
- Opens shops.
- Consumes stamina.

Those actions belong to other systems.

---

# DESIGN GOALS

The system must be:

- Predictable
- Deterministic
- Data-driven
- Easy to modify
- Easy to extend

Schedules should be understandable at a glance.

---

# SCHEDULE MODEL

Each day consists of an ordered list of schedule entries.

Each entry contains:

- Start Time
- End Time
- Task
- Priority
- Location
- Optional Conditions

Only one schedule entry may be active at a time.

---

# DAILY SCHEDULE

Example

06:00

Wake Up

↓

06:30

Water Crops

↓

08:00

Plant Seeds

↓

10:00

Visit Shop

↓

12:00

Lunch

↓

13:00

Talk to Villagers

↓

15:00

Harvest

↓

18:00

Return Home

↓

22:00

Sleep

This is only an example.

Actual schedules are player-defined.

---

# TASK ACTIVATION

When game time reaches the start time of a schedule entry:

The Schedule System activates that task.

Execution is delegated to the Behavior System.

---

# TASK COMPLETION

A task may end because:

- It completed successfully.
- Time expired.
- Conditions became invalid.
- The player edited the schedule.
- Higher-priority task interrupted it.

---

# TASK PRIORITY

Every task has a priority.

Example:

Emergency

↓

Required

↓

Normal

↓

Optional

Higher priority tasks may interrupt lower priority tasks.

---

# CONDITIONS

A schedule entry may include conditions.

Examples:

- Has Seeds
- Has Watering Can
- Crop Ready
- Shop Open
- Sunny Weather
- Friendship Level

If conditions are not satisfied:

The task is skipped.

---

# SKIPPED TASKS

Skipped tasks are never automatically retried.

The player may decide to:

- Ignore them.
- Reschedule them.
- Replace them.

---

# RECURRING TASKS

The Schedule System supports recurring tasks.

Examples:

Daily

Every Monday

Every 3 Days

Every Season

Version 1.0 only requires:

Daily schedules.

---

# PLAYER INTERACTION

The player can:

- Create schedules.
- Delete schedules.
- Reorder schedules.
- Change priorities.
- Change times.
- Enable or disable entries.

The player cannot directly force execution from this system.

---

# DATA MODEL

Each Schedule Entry stores:

Entry ID

Task ID

Start Time

End Time

Priority

Location

Enabled

Conditions

Repeat Rule

---

# PUBLIC API

The Schedule System exposes:

Current Schedule

Current Task

Next Task

Current Entry

GetActiveTask()

GetUpcomingTasks()

AddEntry()

RemoveEntry()

UpdateEntry()

ClearSchedule()

---

# EVENTS

The Schedule System publishes:

OnTaskActivated

OnTaskCompleted

OnTaskSkipped

OnScheduleChanged

OnPriorityChanged

OnEntryAdded

OnEntryRemoved

Other systems subscribe to these events.

---

# SAVE DATA

The following data must be saved:

Current Schedule

Current Entry

Enabled Entries

Task Order

Task Times

Priorities

Repeat Rules

---

# ERROR HANDLING

If overlapping schedule entries exist:

Resolve conflicts using priority.

If priorities are equal:

Earlier entry wins.

The schedule must always remain deterministic.

---

# PERFORMANCE

The Schedule System should never evaluate every task every frame.

Only the current and upcoming entries should be evaluated.

---

# FUTURE EXTENSIONS

Future versions may support:

Multiple schedules

Vacation schedules

Festival schedules

Weather-dependent schedules

Relationship schedules

Profession templates

These features are outside Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

Only one schedule entry is active.

Schedules never execute gameplay logic.

Schedules only describe intent.

Behavior executes actions.

Tasks remain deterministic.

Schedule editing never corrupts runtime state.

---

# ACCEPTANCE CRITERIA

The Schedule System is complete when:

Schedules activate correctly.

Time transitions work.

Task switching works.

Priorities resolve conflicts.

Schedules can be edited.

Schedules persist after save/load.

No gameplay logic exists inside this system.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT