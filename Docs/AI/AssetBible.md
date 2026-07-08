# ASSET BIBLE

Document ID: AI-001

Version: 1.0.0

Status: Frozen

Owner: Technical Design

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the universal rules for every data asset used in Project Hearth.

Every ScriptableObject, configuration asset, database asset and definition asset must follow this specification.

The purpose of this document is to guarantee that every AI coding agent generates assets with a consistent structure.

This document overrides personal preferences and generated conventions.

---

# DESIGN PHILOSOPHY

Project Hearth is a data-driven game.

Gameplay is created by composing immutable data assets with runtime systems.

Assets describe content.

Systems implement behavior.

Runtime stores state.

Assets never store runtime state.

---

# CORE PRINCIPLES

Every asset must satisfy the following principles:

- Immutable after build.
- Serializable.
- Versioned.
- Deterministic.
- Human-readable.
- AI-readable.
- Independent.
- Reusable.

---

# DATA LAYERS

Every gameplay feature must be separated into four layers.

Definition Layer

↓

Runtime Layer

↓

Presentation Layer

↓

Save Layer

Only Definition assets exist inside ScriptableObjects.

---

# DEFINITION ASSETS

Definition assets describe permanent game content.

Examples:

ItemDefinition

CropDefinition

NPCDefinition

BuildingDefinition

ToolDefinition

DialogueDefinition

FurnitureDefinition

RecipeDefinition

SeasonDefinition

FestivalDefinition

WeatherDefinition

Definitions never contain runtime values.

---

# REQUIRED FIELDS

Every Definition asset must include:

Unique ID

Display Name

Description

Version

Icon

Tags

Localization Key

Optional Prefab Reference

Optional Audio Reference

Optional Visual Reference

---

# UNIQUE ID

Every Definition must have a globally unique ID.

Rules:

- Stable forever.
- Never reused.
- Never renamed.
- Never generated at runtime.
- Used by Save files.

Example:

ITEM_TURNIP_SEED

NPC_BLACKSMITH

CROP_CARROT

---

# DISPLAY NAME

Display Name is used only for editor readability.

Gameplay systems must never rely on Display Name.

Gameplay always references IDs.

---

# LOCALIZATION

All player-facing text must use Localization Keys.

Never hardcode text inside gameplay systems.

Example:

item.turnip_seed.name

npc.blacksmith.greeting

---

# TAGS

Definitions may contain Tags.

Examples:

Plantable

Harvestable

Giftable

Edible

Tool

Furniture

Quest

Systems should query Tags instead of hardcoded IDs whenever possible.

---

# PREFABS

Definitions may reference prefabs.

Definitions never instantiate prefabs.

Instantiation belongs to runtime systems.

---

# ICONS

Every visible Definition should have an icon.

Icons are presentation assets.

Gameplay systems never depend on icons.

---

# AUDIO

Optional.

Definitions may reference audio assets.

Audio playback belongs to presentation systems.

---

# VERSIONING

Every Definition includes:

Major Version

Minor Version

Definitions must remain backward compatible whenever possible.

---

# RUNTIME STATE

Runtime data never belongs inside Definition assets.

Examples:

Current Health

Current Growth

Current Quantity

Current Durability

Current Owner

These belong to runtime objects.

---

# SAVE DATA

Save files never serialize Definition assets.

Save files store:

Definition ID

Runtime Values

Version

Definitions are reconstructed after loading.

---

# DEPENDENCY RULES

Definition assets may reference:

Icons

Prefabs

Audio

Other Definitions

Definition assets must never reference:

Runtime Objects

Scene Objects

MonoBehaviours

Managers

Systems

---

# FILE ORGANIZATION

Each Definition Type owns its own folder.

Example:

Definitions/

Items/

Crops/

NPCs/

Buildings/

Recipes/

Definitions should never be mixed.

---

# NAMING

File Name

=

Definition ID

Example

ITEM_TURNIP_SEED.asset

Never use spaces.

Never use localized names.

---

# VALIDATION

Every Definition must pass validation before release.

Validation checks include:

Unique ID

Missing icon

Invalid references

Circular references

Missing localization

Duplicate IDs

---

# EXTENSIBILITY

Future systems should extend existing Definition types whenever possible.

Avoid creating new Definition categories unless necessary.

---

# AI REQUIREMENTS

AI coding agents must:

Never duplicate Definition structures.

Never generate runtime fields inside Definitions.

Always use IDs.

Always follow this document before generating assets.

---

# ACCEPTANCE CRITERIA

The Asset Bible is considered complete when:

Every Definition follows one consistent structure.

Save files depend only on IDs.

Definitions remain immutable.

Gameplay remains data-driven.

AI-generated assets are structurally identical.

---

# CHANGE POLICY

Changes require:

Architecture Review

Human Approval

---

# END OF DOCUMENT