# INTERACTION SYSTEM

Document ID: SYS-008

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- PlayerSystem
- MovementSystem
- BehaviorSystem
- TaskSystem

Related Documents:
- FarmSystem
- InventorySystem
- EconomySystem
- NPCSystem

---

# PURPOSE

The Interaction System is responsible for coordinating every gameplay interaction between an entity and the game world.

It acts as the single gateway through which gameplay actions are executed.

The Interaction System determines how interaction requests are validated and dispatched to specialized systems.

It never owns gameplay rules.

---

# RESPONSIBILITIES

The Interaction System is responsible for:

- Receiving interaction requests.
- Validating interaction conditions.
- Resolving interaction targets.
- Dispatching interactions to the appropriate gameplay system.
- Returning interaction results.
- Publishing interaction events.

---

# NON-RESPONSIBILITIES

The Interaction System never:

- Move entities.
- Execute Tasks.
- Grow crops.
- Modify inventories directly.
- Handle economy logic.
- Store gameplay data.

Gameplay logic belongs to specialized systems.

---

# DESIGN PHILOSOPHY

Every gameplay interaction passes through one unified interface.

Systems must never directly invoke gameplay logic from one another.

Interactions are requests.

Gameplay Systems decide whether those requests succeed.

---

# INTERACTION MODEL

Every interaction contains:

- Interaction ID
- Source Entity
- Target Entity
- Interaction Type
- Parameters
- Timestamp

Interaction requests are runtime objects.

---

# INTERACTION TYPES

Version 1.0 supports:

Farming

- Plant
- Water
- Harvest

NPC

- Talk

Economy

- Buy
- Sell

Inventory

- Pickup
- Drop
- Store

Environment

- Sleep
- Open

Future versions may extend this list.

---

# INTERACTION FLOW

Interaction Request

↓

Validate Request

↓

Resolve Target

↓

Dispatch To System

↓

Execute

↓

Return Result

↓

Publish Event

Every interaction follows this flow.

---

# VALIDATION

Before dispatching:

- Source exists.
- Target exists.
- Target supports interaction.
- Required conditions are satisfied.
- Entity is available.

Invalid requests are rejected.

---

# TARGET RESOLUTION

Targets may be:

- Crop
- NPC
- Shop
- Building
- Storage
- Item
- Tile

Only one target is processed per interaction.

---

# DISPATCHING

Dispatch is based on Interaction Type.

Examples:

Plant

↓

FarmSystem

Harvest

↓

FarmSystem

Talk

↓

NPCSystem

Buy

↓

EconomySystem

Pickup

↓

InventorySystem

The Interaction System never implements gameplay rules.

---

# INTERACTION RESULT

Every interaction returns one of:

Success

Failed

Cancelled

Rejected

TimedOut

The caller is responsible for handling the result.

---

# PUBLIC API

The Interaction System exposes:

Interact()

ValidateInteraction()

CancelInteraction()

GetInteractionState()

GetInteractionResult()

---

# EVENTS

The Interaction System publishes:

OnInteractionStarted

OnInteractionCompleted

OnInteractionFailed

OnInteractionCancelled

OnInteractionRejected

Other systems subscribe through events.

---

# DATA MODEL

Runtime data includes:

Current Interaction

Interaction State

Target

Source

Interaction Result

No persistent gameplay data is stored.

---

# SAVE DATA

Version 1.0

Interactions are not saved.

Loading a save clears active interactions.

Behavior determines whether execution resumes.

---

# ERROR HANDLING

Interaction requests fail when:

- Target is invalid.
- Target is unavailable.
- Validation fails.
- Required conditions are missing.

Errors should never corrupt gameplay state.

---

# PERFORMANCE

Requirements:

- Event-driven architecture.
- No unnecessary allocations.
- No polling inactive interactions.
- Minimal runtime overhead.

---

# FUTURE EXTENSIONS

Possible future additions:

- Multi-target interactions.
- Area interactions.
- Chained interactions.
- Cooperative interactions.
- Context-sensitive interactions.

Not included in Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- Every gameplay interaction passes through this system.
- Gameplay Systems never directly call one another.
- Interaction requests remain stateless.
- Validation always occurs before execution.
- Interaction results are deterministic.

---

# ACCEPTANCE CRITERIA

The Interaction System is complete when:

- Requests are validated correctly.
- Targets resolve correctly.
- Requests dispatch to the correct gameplay system.
- Interaction results are returned correctly.
- Events publish correctly.
- Gameplay Systems remain decoupled.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT