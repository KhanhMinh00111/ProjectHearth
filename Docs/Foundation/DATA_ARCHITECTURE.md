# DATA ARCHITECTURE

Document ID: ARCH-003

Version: 1.0.0

Status: Frozen

Owner: Technical Director

Last Updated: YYYY-MM-DD

Dependencies:
- FOUNDATION-001
- AI-001
- AI-002
- AI-003
- ARCH-001
- ARCH-002

Related Documents:
- EVENT_ARCHITECTURE
- SAVE_ARCHITECTURE

---

# PURPOSE

This document defines how data is organized, stored, loaded, modified, validated, and persisted throughout Project Hearth.

The objective is to ensure that gameplay data remains predictable, maintainable, scalable, and AI-readable.

Every gameplay system must comply with this document.

---

# GOALS

- Single Source of Truth
- Data-driven gameplay
- Minimal duplication
- Explicit ownership
- Versionable data
- Easy balancing
- Easy testing
- AI-friendly structure

---

# NON-GOALS

This document does not define:

- Gameplay mechanics
- UI behavior
- Scene organization
- Rendering
- Audio
- Networking

---

# DATA PHILOSOPHY

Project Hearth is a data-driven game.

Gameplay rules should be expressed through data whenever practical.

Code defines behavior.

Data defines content.

---

# DATA CATEGORIES

The project contains five categories of data.

```
Configuration Data

↓

Runtime State

↓

Persistent Save Data

↓

External Assets

↓

Generated Data
```

Each category has different ownership and lifecycle.

---

# CONFIGURATION DATA

Purpose

Defines static game content.

Examples

- Crop Definitions
- Item Definitions
- NPC Definitions
- Dialogue Trees
- Building Definitions
- Recipe Definitions
- Tool Definitions
- Weather Definitions
- Skill Definitions

Storage

ScriptableObject

Characteristics

- Read-only at runtime
- Version controlled
- Editable in Unity Inspector
- Never modified by gameplay

---

# RUNTIME STATE

Purpose

Represents the current game session.

Examples

- Current Player Position
- Inventory Contents
- Crop Growth
- NPC Schedule State
- Current Weather
- Time of Day
- Active Quests
- Relationship Values

Characteristics

- Mutable
- Exists only while game is running
- Stored in memory
- Can be saved

---

# PERSISTENT SAVE DATA

Purpose

Stores player progression.

Examples

- Inventory
- Money
- Farm
- Relationships
- World State
- Settings
- Progress

Storage

JSON

Characteristics

- Serializable
- Versioned
- Backward compatible
- Independent from Unity objects

---

# EXTERNAL ASSETS

Purpose

Resources used by the game.

Examples

- Sprites
- Audio
- Animations
- Tilemaps
- Fonts
- Localization Tables

Loading

Addressables

Characteristics

- Immutable at runtime
- Loaded on demand
- Managed separately from gameplay state

---

# GENERATED DATA

Purpose

Temporary data created during execution.

Examples

- Pathfinding Results
- Cached UI Data
- Search Results
- Temporary Calculations
- AI Decisions

Characteristics

- Disposable
- Never saved
- Recreated when needed

---

# DATA OWNERSHIP

Every piece of data has exactly one owner.

Examples

Inventory owns Items.

Farm owns Crops.

NPC owns Daily Schedule.

Relationship owns Friendship Value.

Time owns Current Day.

Ownership must never be shared.

---

# DATA FLOW

```
ScriptableObject

↓

Application Layer

↓

Domain Layer

↓

Runtime State

↓

Presentation

↓

Player
```

Data flows downward.

Presentation never modifies configuration directly.

---

# DATA MODIFICATION RULES

Configuration Data

Read Only

Runtime Data

Mutable

Save Data

Mutable through Save Service only

External Assets

Read Only

Generated Data

Temporary

---

# IDENTIFIERS

Every gameplay entity must have a stable identifier.

Examples

ItemID

CropID

NPCID

DialogueID

RecipeID

QuestID

SkillID

Identifiers never change after release.

---

# SERIALIZATION RULES

Serializable

- Primitive Types
- Collections
- Data Objects
- Value Objects

Avoid

- GameObject
- MonoBehaviour
- Scene References
- Unity Components

Save files must remain engine-independent whenever practical.

---

# DATA VALIDATION

Every data object should validate itself.

Examples

Item

- Positive Stack Size
- Valid ID
- Max Stack >= Current Stack

Crop

- Valid Growth Time
- Valid Season
- Valid Harvest Result

Invalid data must never enter runtime.

---

# CONFIGURATION HIERARCHY

```
GameConfig

├── ItemDatabase
├── CropDatabase
├── NPCDatabase
├── RecipeDatabase
├── DialogueDatabase
├── BuildingDatabase
├── SkillDatabase
└── WeatherDatabase
```

Each database owns one content type.

---

# IMMUTABILITY RULES

Configuration assets are immutable during gameplay.

Runtime systems may copy configuration into runtime models.

Gameplay never edits ScriptableObjects directly.

---

# DATA LIFETIME

Configuration

Entire Application Lifetime

Runtime

Current Game Session

Generated

Current Task

Save Data

Across Game Sessions

Assets

Loaded On Demand

---

# VERSIONING

Every save file includes:

- Save Version
- Build Version
- Data Version

Migration must support older save files whenever possible.

---

# ARCHITECTURAL INVARIANTS

The following must always remain true.

- Configuration is immutable.
- Runtime owns mutable state.
- Save data is serialized independently.
- Every entity has one owner.
- Every entity has one stable identifier.
- Configuration never stores runtime state.
- Runtime never edits configuration assets.
- Generated data is never serialized.

---

# SUCCESS CRITERIA

The data architecture is considered successful when:

- Gameplay balancing requires minimal code changes.
- Save files remain compatible across versions.
- Systems share data through contracts.
- AI agents can identify data ownership immediately.
- Data duplication remains minimal.

---

# RELATED DOCUMENTS

FOUNDATION-001

AI-001

AI-002

AI-003

ARCH-001

ARCH-002

EVENT_ARCHITECTURE

SAVE_ARCHITECTURE

---

# CHANGE POLICY

This document is Frozen.

Changes require:

- ADR
- Technical Review
- Human Approval

---

# END OF DOCUMENT