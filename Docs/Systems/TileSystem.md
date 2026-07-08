# TILE SYSTEM

Document ID: SYS-010

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- FarmSystem
- InteractionSystem

Related Documents:
- CropSystem
- ItemSystem
- SaveSystem

---

# PURPOSE

The Tile System manages every farm tile within the game world.

A Tile represents the smallest interactive unit of farmland.

Gameplay systems interact with Tiles instead of directly modifying the world.

The Tile System owns tile state but never owns crop logic or item logic.

---

# RESPONSIBILITIES

The Tile System is responsible for:

- Creating farm tiles.
- Managing tile state.
- Validating tile operations.
- Tracking tile occupancy.
- Providing tile queries.
- Publishing tile events.

---

# NON-RESPONSIBILITIES

The Tile System never:

- Grow crops.
- Water crops over time.
- Manage inventory.
- Execute interactions.
- Control farm progression.
- Manage economy.

---

# DESIGN PHILOSOPHY

Every gameplay action affecting farmland must operate through a Tile.

A Tile is the foundation of farming gameplay.

Tile behavior should remain lightweight, deterministic, and reusable.

---

# TILE MODEL

Each Tile contains:

- Tile ID
- Position
- Region ID
- Current State
- Soil Type
- Moisture State
- Occupancy
- Current Crop ID (optional)

The Tile does not own Crop behavior.

---

# TILE STATES

Each Tile may be in one of the following states:

Empty

Prepared

Occupied

Blocked

Disabled

Only one state may be active at a time.

---

# SOIL TYPES

Version 1.0 supports:

- Normal Soil

Future versions may support:

- Rich Soil
- Sandy Soil
- Rocky Soil
- Magical Soil

Only Normal Soil is implemented.

---

# MOISTURE STATES

Each Tile tracks moisture independently.

Version 1.0:

- Dry
- Watered

Watered status resets at the beginning of a new in-game day unless modified by future weather systems.

---

# OCCUPANCY

A Tile may contain:

- Nothing
- One Crop

Future versions may additionally support:

- Decorations
- Buildings
- Machines

Version 1.0 allows only one crop per tile.

---

# TILE VALIDATION

Before allowing an operation:

The Tile System validates:

- Tile exists.
- Tile belongs to an unlocked farm region.
- Tile is not blocked.
- Tile supports the requested operation.

Invalid operations are rejected.

---

# TILE OPERATIONS

Supported Version 1.0 operations:

- Prepare Tile
- Plant Crop
- Water Tile
- Harvest Crop
- Clear Tile

Operations modify tile state but delegate gameplay logic to specialized systems.

---

# TILE QUERIES

The Tile System provides queries such as:

- GetTile()
- GetNeighborTiles()
- GetTilesInRegion()
- GetEmptyTiles()
- GetOccupiedTiles()

Query operations never modify gameplay state.

---

# PUBLIC API

The Tile System exposes:

CreateTiles()

GetTile()

UpdateTileState()

SetMoisture()

AssignCrop()

RemoveCrop()

ValidateOperation()

ResetDailyState()

---

# EVENTS

The Tile System publishes:

OnTileCreated

OnTileStateChanged

OnTileWatered

OnCropAssigned

OnCropRemoved

OnTileReset

---

# DATA MODEL

Persistent Tile Data:

Tile ID

Current State

Soil Type

Moisture State

Current Crop ID

Region ID

---

# SAVE DATA

Persist:

All Tile states

Current moisture

Current crop references

Unlocked regions

No duplicated crop data should be stored.

---

# ERROR HANDLING

Reject:

Invalid Tile IDs

Invalid State transitions

Multiple crops on one Tile

Invalid moisture values

Never allow inconsistent Tile states.

---

# PERFORMANCE

Requirements:

- Constant-time Tile lookup.
- Efficient neighbor queries.
- Event-driven updates.
- Support thousands of Tiles in the future.

---

# FUTURE EXTENSIONS

Possible future additions:

- Fertilizer
- Soil quality
- Terrain modifiers
- Multi-layer tiles
- Irrigation systems
- Machines

Not included in Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- Every Crop occupies exactly one Tile.
- Every Tile belongs to one Farm.
- A Tile owns its state.
- Crop logic belongs to the Crop System.
- Tile operations are deterministic.

---

# ACCEPTANCE CRITERIA

The Tile System is complete when:

- Tiles can be created.
- Tile state transitions are valid.
- Crops can be assigned and removed.
- Moisture updates correctly.
- Queries return consistent results.
- Save/Load preserves Tile state.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT