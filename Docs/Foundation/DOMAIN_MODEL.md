# DOMAIN MODEL

Document ID: ARCH-004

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
- ARCH-003

Related Documents:
- EVENT_ARCHITECTURE
- SAVE_ARCHITECTURE

---

# PURPOSE

This document defines the core business domains of Project Hearth.

It identifies the primary entities, aggregate roots, ownership boundaries, and relationships between gameplay systems.

The Domain Model represents the game world independently of Unity.

It is the canonical reference for gameplay architecture.

---

# GOALS

- Clearly define business domains.
- Prevent circular dependencies.
- Establish ownership boundaries.
- Support scalable gameplay systems.
- Keep business logic engine-independent.

---

# NON-GOALS

This document does not define:

- UI
- Rendering
- Save implementation
- Networking
- Audio
- Scene organization

---

# DOMAIN OVERVIEW

```

```
                 World
                   │
        ┌──────────┼──────────┐
        │          │          │
     Player      NPC       Environment
        │          │          │
        ├────┐     │     ┌────┤
        │    │     │     │
 Inventory Skills Dialogue Weather
        │
     Economy
        │
     Crafting
        │
       Farm
```

---

# CORE DOMAINS

The project currently consists of the following domains.

- Player
- Inventory
- Farm
- Crop
- NPC
- Dialogue
- Relationship
- Economy
- Crafting
- Time
- Weather
- World
- Save
- Settings

Future domains require approval.

---

# PLAYER DOMAIN

Purpose

Represents the player.

Owns

- Inventory
- Wallet
- Skills
- Statistics
- Schedule
- Current Tool

Does NOT Own

- NPC
- World
- Weather
- Time

---

# INVENTORY DOMAIN

Purpose

Stores player-owned items.

Owns

- Item Slots
- Stack Counts
- Item References

Does NOT Own

- Item Definitions
- Craft Recipes
- Crop Definitions

Depends On

Item Database

---

# FARM DOMAIN

Purpose

Represents the player's farm.

Owns

- Farm Tiles
- Buildings
- Planted Crops

Depends On

Crop Definitions

Season

Weather

---

# CROP DOMAIN

Purpose

Represents runtime crop state.

Owns

- Growth Stage
- Water State
- Health
- Harvest Status

Does NOT Own

Crop Definition

---

# NPC DOMAIN

Purpose

Represents villagers.

Owns

- Schedule
- Current Location
- Mood
- Friendship
- Daily Routine

Does NOT Own

Dialogue Database

---

# DIALOGUE DOMAIN

Purpose

Controls conversations.

Owns

- Current Dialogue
- Dialogue Progress
- Choice State

Depends On

Dialogue Database

Relationship

Quest State

---

# RELATIONSHIP DOMAIN

Purpose

Tracks social progress.

Owns

- Friendship Points
- Gifts
- Interaction History

---

# TIME DOMAIN

Purpose

Controls game time.

Owns

- Minute
- Hour
- Day
- Month
- Year
- Season

Publishes

Time Events

Does NOT Own

Weather

---

# WEATHER DOMAIN

Purpose

Controls weather state.

Owns

- Current Weather
- Forecast
- Weather Duration

Depends On

Season

---

# ECONOMY DOMAIN

Purpose

Controls player economy.

Owns

- Currency
- Prices
- Transactions

---

# CRAFTING DOMAIN

Purpose

Creates new items.

Owns

- Active Recipe
- Craft Queue

Depends On

Inventory

Recipe Database

---

# WORLD DOMAIN

Purpose

Represents the game world.

Owns

- Maps
- Spawn Points
- Warp Points
- Environment State

Does NOT Own

Player

---

# SAVE DOMAIN

Purpose

Coordinates persistence.

Owns

- Save Slots
- Save Metadata
- Version

Never owns gameplay.

---

# OWNERSHIP RULES

Every runtime object has exactly one owner.

Examples

Player owns Inventory.

Farm owns Farm Tiles.

Farm Tile owns Crop.

NPC owns Schedule.

Time owns Current Time.

Ownership must never overlap.

---

# RELATIONSHIP RULES

Domains communicate through:

Interfaces

Events

Commands

Never through direct mutable references.

---

# AGGREGATE ROOTS

Aggregate Roots include:

- Player
- Farm
- World
- NPC
- Save

Child objects must be accessed through their aggregate root.

---

# VALUE OBJECTS

Examples

- Position
- ItemStack
- Money
- Date
- Time
- WeatherState

Value Objects are immutable.

---

# DOMAIN EVENTS

Examples

- CropHarvested
- CropPlanted
- DayStarted
- DayEnded
- WeatherChanged
- ItemCrafted
- NPCTalked
- RelationshipChanged

Events connect domains.

---

# DOMAIN INVARIANTS

The following statements must always remain true.

- Every Item belongs to exactly one Inventory.
- Every Crop belongs to exactly one Farm Tile.
- Every Farm Tile belongs to one Farm.
- Every NPC owns one Schedule.
- Time is controlled only by Time Domain.
- Weather is controlled only by Weather Domain.
- Save never owns gameplay state directly.

---

# SUCCESS CRITERIA

The Domain Model is successful when:

- Every gameplay object has a clear owner.
- Domain boundaries remain stable.
- Gameplay systems remain loosely coupled.
- Future AI agents can understand gameplay architecture quickly.

---

# RELATED DOCUMENTS

FOUNDATION-001

ARCH-001

ARCH-002

ARCH-003

EVENT_ARCHITECTURE

SAVE_ARCHITECTURE

---

# CHANGE POLICY

Changes require:

ADR

Architecture Review

Human Approval

---

# END OF DOCUMENT