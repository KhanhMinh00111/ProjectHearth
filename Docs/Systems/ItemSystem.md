# ITEM SYSTEM

Document ID: SYS-011

Version: 1.0.0

Status: Frozen

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD

Dependencies:
- InteractionSystem

Related Documents:
- InventorySystem
- EconomySystem
- CropSystem
- NPCSystem

---

# PURPOSE

The Item System defines every collectible, usable, tradable, or placeable object in Project Hearth.

An Item Definition represents immutable game data.

Runtime state belongs to Inventory or World systems.

The Item System never owns inventories or gameplay progression.

---

# RESPONSIBILITIES

The Item System is responsible for:

- Defining item data.
- Managing item definitions.
- Providing item metadata.
- Providing item lookup.
- Validating item references.
- Categorizing items.

---

# NON-RESPONSIBILITIES

The Item System never:

- Store quantities.
- Manage inventories.
- Execute gameplay effects.
- Handle buying or selling.
- Spawn world objects.
- Save player inventory.

---

# DESIGN PHILOSOPHY

Every item is immutable.

Item Definitions are read-only.

Gameplay changes runtime state, never Item Definitions.

Version 1.0 uses ScriptableObjects for all Item Definitions.

---

# ITEM MODEL

Every Item Definition contains:

- Item ID
- Display Name
- Description
- Category
- Icon
- World Prefab (optional)
- Stack Size
- Sell Price
- Buy Price
- Rarity
- Tags

---

# ITEM CATEGORIES

Version 1.0 supports:

Seed

Crop

Tool

Food

Material

Furniture

Quest Item

Miscellaneous

Future versions may add additional categories.

---

# ITEM ID

Every Item Definition has a unique Item ID.

Rules:

- Never reused.
- Never modified after release.
- Used by save files.
- Used by networking (future).
- Used by economy.

Item IDs must remain stable across versions.

---

# ITEM STACKING

Each Item Definition specifies:

Maximum Stack Size.

Examples:

Seed

Maximum Stack

999

Tool

Maximum Stack

1

Furniture

Maximum Stack

99

Stack size belongs to the Item Definition.

Current quantity belongs to Inventory.

---

# ITEM TAGS

Items may contain Tags.

Examples:

Plantable

Harvestable

Edible

Gift

Tool

Placeable

Quest

Tags allow systems to identify item capabilities without hardcoding item types.

---

# ITEM RARITY

Version 1.0

Common

Uncommon

Rare

Epic

Legendary

Rarity affects presentation only.

Gameplay balancing belongs elsewhere.

---

# ITEM VALIDATION

Every Item Definition must satisfy:

- Unique ID.
- Valid Category.
- Valid Icon.
- Positive Stack Size.
- Non-negative Prices.

Invalid Item Definitions must never load.

---

# PUBLIC API

The Item System exposes:

GetItem()

FindItem()

GetItemsByCategory()

GetItemsByTag()

IsValidItem()

GetStackLimit()

---

# EVENTS

The Item System publishes:

OnItemDatabaseLoaded

OnItemValidationFailed

Version 1.0 item definitions are immutable and therefore rarely generate runtime events.

---

# DATA MODEL

Immutable Definition Data:

Item ID

Display Name

Description

Category

Icon

Prefab

Stack Size

Buy Price

Sell Price

Rarity

Tags

No runtime quantities are stored.

---

# SAVE DATA

The Item System saves nothing.

Save files reference Item IDs only.

Runtime ownership belongs to Inventory.

---

# ERROR HANDLING

Reject:

Duplicate IDs

Negative prices

Missing icons

Invalid categories

Missing stack size

The game must fail fast during initialization if the Item Database is invalid.

---

# PERFORMANCE

Requirements:

- O(1) lookup by Item ID.
- Cached category lookup.
- Cached tag lookup.
- Immutable runtime access.

---

# FUTURE EXTENSIONS

Possible future additions:

- Durability
- Quality Levels
- Enchantments
- Crafting Recipes
- Localization Metadata
- Dynamic Item Variants

Not included in Version 1.0.

---

# INVARIANTS

The following statements must always remain true:

- Item Definitions are immutable.
- Item IDs are globally unique.
- Runtime quantities never exist inside Item Definitions.
- Save files reference Item IDs only.
- Gameplay systems never modify Item Definitions.

---

# ACCEPTANCE CRITERIA

The Item System is complete when:

- Item Definitions load successfully.
- Duplicate IDs are rejected.
- Lookup functions operate in constant time.
- Categories and Tags work correctly.
- Save files can resolve Item IDs.
- Runtime systems never modify Item Definitions.

---

# CHANGE POLICY

Changes require:

Gameplay Review

Human Approval

---

# END OF DOCUMENT