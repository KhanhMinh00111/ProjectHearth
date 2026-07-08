# TASK SYSTEM

Document ID: SYS-003

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- TimeSystem
- ScheduleSystem

Related Documents:
- RoutineSystem
- BehaviorSystem
- PlayerSystem
- FarmSystem
- InventorySystem

---

# PURPOSE

The Task System defines the structure and lifecycle of every gameplay action that can be executed by the player character.

Tasks describe **what** should be done.

Tasks never define **how** the action is performed.

Execution is delegated to the Behavior System.

---

# DESIGN PHILOSOPHY

Every repeatable gameplay action is represented as a Task.

Examples include:

- Walk
- Plant Crop
- Water Crop
- Harvest Crop
- Buy Item
- Sell Item
- Talk To NPC
- Sleep
- Store Item

The gameplay should expand primarily by adding new Task types rather than modifying existing systems.

---

# RESPONSIBILITIES

The Task System is responsible for:

- Defining task structure.
- Managing task lifecycle.
- Tracking execution status.
- Evaluating execution conditions.
- Providing task metadata.
- Reporting task completion.

---

# NON-RESPONSIBILITIES

The Task System never:

- Moves characters.
- Changes inventory.
- Grows crops.
- Opens UI.
- Performs pathfinding.
- Plays animations.

Those responsibilities belong to specialized systems.

---

# TASK MODEL

Every Task contains:

- Task ID
- Task Type
- Display Name
- Description
- Priority
- Target
- Conditions
- Parameters
- Estimated Duration
- Interruptible
- Repeatable

Tasks contain only data.

No gameplay logic is stored inside a Task definition.

---

# TASK LIFECYCLE

Every Task progresses through the following states:

Created

↓

Queued

↓

Ready

↓

Running

↓

Completed

or

Failed

or

Cancelled

A completed Task cannot return to a previous state.

---

# TASK STATES

## Created

Task has been generated but is not yet scheduled.

## Queued

Task is waiting for execution.

## Ready

All execution conditions are satisfied.

## Running

Behavior System is currently executing the task.

## Completed

Execution finished successfully.

## Failed

Execution could not be completed.

## Cancelled

Execution stopped intentionally.

---

# TASK TYPES

Version 1.0 includes:

Movement

- WalkToLocation

Farming

- PlantCrop
- WaterCrop
- HarvestCrop

Interaction

- TalkToNPC
- OpenShop

Inventory

- PickUpItem
- DropItem
- StoreItem

Economy

- BuyItem
- SellItem

Lifestyle

- Sleep

Future versions may introduce additional task types.

---

# TASK PARAMETERS

Tasks may contain parameters.

Examples:

PlantCrop

- Crop Type
- Target Tile

Walk

- Destination

Talk

- NPC ID

Buy Item

- Shop ID
- Item ID
- Quantity

Parameters must be serializable.

---

# EXECUTION CONDITIONS

A Task may only execute when all required conditions are satisfied.

Examples:

- Required tool equipped.
- Required item available.
- Target exists.
- Target is reachable.
- Shop is open.
- Correct season.
- Correct time.

---

# FAILURE CONDITIONS

A Task fails when:

- Target disappears.
- Required item is missing.
- Destination becomes unreachable.
- Time expires.
- Higher priority task interrupts execution.

Failure reasons should be reported.

---

# INTERRUPTIBILITY

Tasks define whether interruption is allowed.

Examples:

Interruptible

- Walking
- Talking

Non-interruptible

- Sleeping
- Saving

Version 1.0 only requires simple interruption rules.

---

# PRIORITY

Each Task has a priority level.

Emergency

Required

Normal

Optional

Higher priority Tasks may replace lower priority Tasks.

---

# PUBLIC API

The Task System exposes:

CreateTask()

QueueTask()

CancelTask()

CompleteTask()

FailTask()

GetTaskStatus()

GetCurrentTask()

GetQueuedTasks()

---

# EVENTS

The Task System publishes:

OnTaskCreated

OnTaskQueued

OnTaskStarted

OnTaskCompleted

OnTaskFailed

OnTaskCancelled

OnTaskInterrupted

The system never directly executes gameplay logic.

---

# SAVE DATA

The following values must be persisted:

Queued Tasks

Running Task

Task Parameters

Task State

Task Progress

---

# DATA REQUIREMENTS

Tasks should be fully data-driven.

Task definitions should be external assets.

Runtime state must never be stored inside definition assets.

---

# PERFORMANCE

The Task System should:

- Minimize allocations.
- Reuse runtime objects where appropriate.
- Avoid scanning every Task every frame.
- Evaluate only active and queued Tasks.

---

# FUTURE EXTENSIONS

Planned future support:

- Composite Tasks
- Task Chains
- Conditional Tasks
- Randomized Tasks
- Shared Tasks
- Cooperative Tasks
- Background Tasks

These are outside Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- A Task represents intent, not implementation.
- Task definitions are immutable at runtime.
- Every Task has exactly one lifecycle state.
- Execution belongs to the Behavior System.
- Scheduling belongs to the Schedule System.
- Tasks remain deterministic.

---

# ACCEPTANCE CRITERIA

The Task System is complete when:

- New Task types can be added without modifying existing systems.
- Task lifecycle behaves correctly.
- Conditions are evaluated correctly.
- Failures are reported.
- Queue ordering is deterministic.
- Save and Load preserve Task state.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT