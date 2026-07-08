# BEHAVIOR SYSTEM

Document ID: SYS-004

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- TimeSystem
- ScheduleSystem
- TaskSystem

Related Documents:
- RoutineSystem
- PlayerSystem
- FarmSystem
- NPCSystem

---

# PURPOSE

The Behavior System is responsible for executing Tasks.

It converts task intent into gameplay actions.

It is the bridge between planning and gameplay.

The Behavior System never decides what should be done.

It only decides how to perform the current Task.

---

# RESPONSIBILITIES

The Behavior System is responsible for:

- Executing Tasks.
- Moving the character.
- Interacting with gameplay systems.
- Monitoring execution progress.
- Detecting execution failure.
- Reporting execution results.

---

# NON-RESPONSIBILITIES

The Behavior System never:

- Creates Tasks.
- Schedules Tasks.
- Chooses priorities.
- Advances time.
- Makes economic decisions.
- Creates gameplay objectives.

---

# DESIGN PHILOSOPHY

Behavior must be deterministic.

Given the same Task and world state, execution should always produce the same result.

Behavior should remain simple and modular.

Each Task type should have its own executor.

---

# EXECUTION PIPELINE

Every Task follows the same pipeline.

Task Received

↓

Validate Preconditions

↓

Acquire Target

↓

Move To Target

↓

Perform Interaction

↓

Verify Result

↓

Report Outcome

The pipeline should remain consistent across all Task types.

---

# EXECUTION STATES

Idle

↓

Preparing

↓

Moving

↓

Executing

↓

Waiting

↓

Completed

or

Failed

or

Cancelled

Only one execution state may be active at any time.

---

# TASK EXECUTORS

Each Task Type is executed by a dedicated executor.

Examples:

WalkExecutor

PlantCropExecutor

WaterCropExecutor

HarvestCropExecutor

TalkExecutor

BuyExecutor

SellExecutor

SleepExecutor

Adding a new Task should require adding a new executor rather than modifying existing ones.

---

# PRECONDITIONS

Before execution begins:

- Task is valid.
- Target exists.
- Required items are available.
- Required tools are equipped.
- Character is available.

Execution must not start if any required condition fails.

---

# MOVEMENT

If the Task requires movement:

- Determine destination.
- Request pathfinding.
- Move toward target.
- Detect arrival.

Movement implementation belongs to the movement subsystem.

Behavior only requests movement.

---

# INTERACTION

When the destination is reached:

- Execute interaction.
- Wait for completion.
- Verify success.

Behavior never modifies gameplay data directly.

It communicates with specialized systems.

---

# FAILURE HANDLING

Execution fails when:

- Target disappears.
- Path cannot be found.
- Required item is missing.
- Task is cancelled.
- World state changes.

Failure reasons must be reported to the Task System.

---

# RETRY POLICY

Version 1.0

No automatic retries.

Failed Tasks are returned to the Schedule System.

Future versions may introduce configurable retry behavior.

---

# EVENTS

The Behavior System publishes:

OnBehaviorStarted

OnBehaviorCompleted

OnBehaviorFailed

OnBehaviorCancelled

OnMovementStarted

OnMovementCompleted

Other systems may subscribe to these events.

---

# PUBLIC API

The Behavior System exposes:

ExecuteTask()

CancelExecution()

PauseExecution()

ResumeExecution()

GetExecutionState()

IsExecuting()

CurrentTask()

---

# DATA MODEL

Runtime data includes:

Current Task

Execution State

Current Target

Movement Status

Interaction Status

Failure Reason

No persistent gameplay data is owned by this system.

---

# SAVE DATA

Version 1.0

Behavior execution is not saved.

When loading a save:

- Cancel current execution.
- Restore Schedule.
- Resume from the appropriate Task.

This simplifies save/load behavior.

---

# PERFORMANCE

Requirements:

- Only one active behavior for the player.
- No per-frame polling of inactive Tasks.
- Avoid unnecessary allocations.
- Event-driven whenever possible.

---

# FUTURE EXTENSIONS

Possible future additions:

- NPC Behaviors
- Cooperative Behaviors
- Interrupt Recovery
- Composite Behaviors
- Animation Blending
- Smart Obstacle Avoidance

Not included in Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- Behavior executes exactly one Task at a time.
- Behavior never schedules Tasks.
- Behavior never creates Tasks.
- Task execution is deterministic.
- Movement is delegated.
- Gameplay state changes occur through specialized systems.

---

# ACCEPTANCE CRITERIA

The Behavior System is complete when:

- Tasks execute successfully.
- Movement requests function correctly.
- Interactions complete as expected.
- Failures are reported.
- Cancellation works.
- Execution state remains consistent.
- New Task executors can be added without modifying existing executors.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT