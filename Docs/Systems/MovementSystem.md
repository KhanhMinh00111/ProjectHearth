# MOVEMENT SYSTEM

Document ID: SYS-007

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- PlayerSystem
- BehaviorSystem
- TimeSystem

Related Documents:
- InteractionSystem
- FarmSystem
- NPCSystem

---

# PURPOSE

The Movement System is responsible for moving entities throughout the game world.

Movement is a reusable gameplay service.

It can be used by:

- Player
- NPCs
- Future animals
- Future automation helpers

The Movement System executes movement requests but never decides where an entity should go.

Destination selection belongs to higher-level systems.

---

# RESPONSIBILITIES

The Movement System is responsible for:

- Path requests.
- Path following.
- Position updates.
- Arrival detection.
- Movement interruption.
- Movement validation.

---

# NON-RESPONSIBILITIES

The Movement System never:

- Create Tasks.
- Select destinations.
- Perform interactions.
- Play gameplay logic.
- Consume Energy.
- Trigger progression.

---

# DESIGN PHILOSOPHY

Movement should behave identically regardless of who is moving.

Player movement and NPC movement share the same implementation.

Movement must be deterministic whenever possible.

---

# MOVEMENT MODEL

Every movement request contains:

- Entity ID
- Destination
- Movement Speed
- Stop Distance
- Priority

Movement requests are temporary runtime objects.

---

# MOVEMENT STATES

Idle

↓

Path Requested

↓

Path Calculated

↓

Moving

↓

Arrived

or

Failed

or

Cancelled

Only one state may be active at a time.

---

# MOVEMENT REQUEST

A movement request contains:

Destination

Acceptable Arrival Distance

Movement Speed

Priority

Cancellation Token

Movement Mode

---

# MOVEMENT MODES

Version 1.0

Walk

Future versions:

Run

Mounted

Vehicle

Teleport

Only Walk is implemented in Version 1.0.

---

# PATHFINDING

The Movement System requests a path from the Pathfinding Service.

The pathfinding algorithm is an implementation detail.

Gameplay systems must not depend on a specific pathfinding solution.

---

# ARRIVAL

Movement completes when:

Distance to destination <= Stop Distance.

Arrival publishes an event.

Movement does not automatically start interactions.

---

# FAILURE CONDITIONS

Movement fails when:

- No valid path exists.
- Destination becomes invalid.
- Request is cancelled.
- Entity becomes unavailable.

Failures are reported to the Behavior System.

---

# INTERRUPTION

Movement may be interrupted by:

Higher priority Task

Pause

Sleep

Loading

Cancellation

Interrupted movement should cleanly terminate.

---

# PUBLIC API

The Movement System exposes:

MoveTo()

CancelMovement()

PauseMovement()

ResumeMovement()

CurrentDestination()

CurrentState()

IsMoving()

---

# EVENTS

The Movement System publishes:

OnMovementStarted

OnMovementPaused

OnMovementResumed

OnMovementCancelled

OnMovementCompleted

OnMovementFailed

---

# DATA MODEL

Runtime data includes:

Current Destination

Current Path

Current State

Movement Speed

Remaining Distance

No persistent gameplay data is owned by this system.

---

# SAVE DATA

Version 1.0

Movement state is not saved.

After loading:

Behavior determines whether movement should resume.

---

# PERFORMANCE

Requirements:

- Event-driven whenever possible.
- Recalculate paths only when necessary.
- Avoid unnecessary allocations.
- Support future scalability for multiple moving entities.

---

# FUTURE EXTENSIONS

Possible future additions:

- Dynamic obstacle avoidance.
- Group movement.
- Smart path optimization.
- Different terrain movement costs.
- Mounts.
- Vehicles.

These are outside Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- Movement never creates gameplay decisions.
- Movement only follows requests.
- Movement is reusable by any entity.
- Pathfinding implementation is replaceable.
- Arrival never automatically triggers gameplay interactions.

---

# ACCEPTANCE CRITERIA

The Movement System is complete when:

- Entities can move to valid destinations.
- Arrival is detected correctly.
- Invalid paths fail gracefully.
- Movement interruption functions correctly.
- Movement integrates with the Behavior System.
- New entity types can reuse the Movement System without modification.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT