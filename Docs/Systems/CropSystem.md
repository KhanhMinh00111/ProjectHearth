# CROP SYSTEM

Document ID: SYS-013

Version: 1.0.0

Status: Production Specification

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD


---

# PURPOSE

The Crop System manages all crop-related gameplay in Project Hearth.

The system is responsible for:

- Planting crops.
- Tracking crop growth.
- Processing daily growth.
- Handling watering state.
- Harvesting crops.
- Removing completed crops.

The Crop System does not control:

- Inventory storage.
- Economy.
- Player movement.
- Farm tiles.
- Visual rendering.

The Crop System coordinates crop gameplay through existing systems.

---

# DESIGN PHILOSOPHY

Crops are data-driven gameplay objects.

A crop consists of three layers:

Crop Definition

↓

Crop Runtime

↓

Crop View


Each layer has a single responsibility.


---

# ARCHITECTURE

```
CropDefinition
        |
        |
        v

CropRuntime
        |
        |
        v

CropView
```


## CropDefinition

Immutable configuration.

Stored as ScriptableObject.


## CropRuntime

Mutable gameplay state.

Stored in memory and serialized by SaveSystem.


## CropView

Presentation layer.

Responsible only for visual representation.

---

# RESPONSIBILITIES

The Crop System is responsible for:

- Creating crop runtime instances.
- Managing crop lifecycle.
- Processing growth.
- Validating crop actions.
- Publishing crop events.


---

# NON-RESPONSIBILITIES

The Crop System does not:

- Store inventory items.
- Manage money.
- Spawn player actions.
- Control player movement.
- Render sprites.
- Save directly to disk.

---

# CROP DEFINITION

CropDefinition contains immutable data.


Required fields:


## Identity

Crop ID

Example:

```
CROP_TURNIP
```


Display Name


Localization Key



---

## Growth Data

Growth Duration

Unit:

In-game days


Example:

```
5 days
```


Growth Stages:

Example:

```
Seed

↓

Sprout

↓

Growing

↓

Mature

```


---

## Harvest Data

Harvest Item ID

Example:

```
ITEM_TURNIP
```


Harvest Quantity


Example:

```
1-3
```


---

## Visual Data

Icon

Growth Sprites

Harvest Sprite

Optional Animation Reference


---

# CROP RUNTIME

CropRuntime represents an active planted crop.


Contains:


Crop ID


Tile ID


Plant Date


Current Growth Day


Current Growth Stage


Watered Today


Is Mature


Is Dead


---

# CROP STATES

Crop lifecycle:


```
Empty

↓

Seed

↓

Growing

↓

Mature

↓

Harvested
```


Optional failure state:


```
Growing

↓

Dead
```


---

# GROWTH LOGIC

Growth is calculated by in-game days.


Crops do not use frame-based growth.


Example:


Day 1:

Plant


Day 2:

Growth = 1


Day 3:

Growth = 2


Day 5:

Mature


---

# DAILY UPDATE FLOW


When a new day starts:


TimeSystem

↓

CropSystem.OnNewDay()

↓

Process All Active Crops

↓

Update Growth

↓

Reset Water State

↓

Publish Events


---

# WATERING SYSTEM


Version 1.0:


A crop requires watering to grow.


Rules:


If watered:

Growth progresses.


If not watered:

Growth does not progress.


No penalty system in Version 1.0.


Future systems may add:

- Crop death.
- Weather.
- Irrigation.


---

# PLANTING FLOW


Player Action:

Plant Seed


Flow:


InteractionSystem

↓

TileSystem Validation

↓

Inventory Remove Seed

↓

CropSystem Create Runtime

↓

Assign Crop To Tile

↓

Create CropView

↓

Publish OnCropPlanted


---

# HARVEST FLOW


Player Action:

Harvest Crop


Flow:


InteractionSystem

↓

CropSystem Validate Harvest

↓

Create Harvest Result

↓

Inventory Add Item

↓

Remove Crop From Tile

↓

Destroy CropView

↓

Publish OnCropHarvested


---

# PUBLIC API


The Crop System exposes:


## Plant Crop

```
PlantCrop(
TileID,
CropID
)
```


Creates a new CropRuntime.


---


## Water Crop

```
WaterCrop(
CropID
)
```


Sets:

WateredToday = true


---


## Harvest Crop

```
HarvestCrop(
CropID
)
```


Returns harvest result.


---


## Remove Crop

```
RemoveCrop(
CropID
)
```


Removes crop from world.


---


## Get Crop

```
GetCrop(
CropID
)
```


Returns CropRuntime.


---

# EVENTS


The Crop System publishes:


## OnCropPlanted

Payload:

CropID

TileID


---

## OnCropWatered

Payload:

CropID


---

## OnCropGrowthChanged

Payload:

CropID

OldStage

NewStage


---

## OnCropMature

Payload:

CropID


---

## OnCropHarvested

Payload:

CropID

HarvestItemID

Quantity


---

# DATA STORAGE


The Crop System owns:

Active Crop Runtime Collection


Example:


```
Dictionary<CropID, CropRuntime>
```


Tile ownership remains with TileSystem.


---

# SAVE DATA


CropSaveData contains:


Crop ID


Tile ID


Plant Date


Growth Day


Current Stage


Water State


Dead State


---

# PERFORMANCE REQUIREMENTS


Version 1.0 target:


Support:

1000 active crops


Daily update only.


No Update() loop.


No per-frame processing.


---

# ERROR HANDLING


Reject:


Invalid Crop ID


Invalid Tile


Planting on occupied Tile


Harvest immature crop


Missing Harvest Item


Invalid Growth State


System must never create corrupted CropRuntime.


---

# FUTURE EXTENSIONS


Not implemented in Version 1.0:


- Crop Quality
- Fertilizer
- Seasons
- Weather Effects
- Multiple Harvest Crops
- Rare Mutations
- Crop Genetics
- Automated Farming Machines


---

# IMPLEMENTATION CHECKLIST


## Data Layer

□ Create CropDefinition

□ Create CropRuntime

□ Create CropSaveData


---

## Gameplay Layer

□ Implement CropSystem

□ Implement PlantCrop()

□ Implement WaterCrop()

□ Implement HarvestCrop()

□ Implement RemoveCrop()


---

## Integration

□ Connect TileSystem

□ Connect InventorySystem

□ Connect TimeSystem

□ Connect InteractionSystem


---

## Presentation

□ Create CropView

□ Display Growth Stages

□ Update Visual State


---

## Testing

□ Plant crop successfully

□ Cannot plant on occupied tile

□ Crop grows after new day

□ Water affects growth

□ Harvest gives correct item

□ Save/Load preserves crop state


---

# ACCEPTANCE CRITERIA


Crop System is complete when:


- Player can plant seeds.
- Crop progresses through growth stages.
- Player can water crops.
- Player can harvest crops.
- Harvested items enter inventory.
- Crop state survives save/load.
- System works without Update().
- Architecture rules remain unchanged.


---

# CHANGE POLICY


Changes require:

Gameplay Review

Human Approval


---

# END OF DOCUMENT