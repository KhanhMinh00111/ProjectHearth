# NAMING CONVENTION

Document ID: AI-004

Version: 1.0.0

Status: Frozen

Owner: Technical Design

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the official naming conventions for Project Hearth.

All AI coding agents and developers must follow these rules when creating files, folders, classes, methods, variables, assets, and identifiers.

Consistency is preferred over personal coding style.

---

# GENERAL PRINCIPLES

Names must be:

- Clear
- Descriptive
- Consistent
- Predictable
- English only

Avoid abbreviations unless they are universally understood.

---

# LANGUAGE

All identifiers must use English.

Never mix English and other languages inside source code.

Localization is handled through Localization Keys.

---

# FILE NAMES

Each source file contains one primary type.

File name must exactly match the primary class name.

Examples:

PlayerController.cs

InventorySystem.cs

CropRuntime.cs

DialogueDefinition.cs

---

# FOLDER NAMES

Folders use PascalCase.

Examples:

Gameplay

Inventory

Crop

Systems

Definitions

Never use:

misc

temp

new

backup

old

---

# CLASS NAMES

Classes use PascalCase.

Examples:

PlayerController

CropRuntime

InventorySystem

TimeManager

Avoid generic names:

Manager

Helper

Util

Data

Object

---

# INTERFACE NAMES

Interfaces begin with I.

Examples:

IInventory

ISaveable

IMovementController

---

# ENUMS

Enum names use PascalCase.

Enum values also use PascalCase.

Example:

CropState

Seed

Growing

Harvestable

Dead

---

# METHODS

Methods use PascalCase.

Method names begin with a verb.

Examples:

AddItem()

RemoveItem()

HarvestCrop()

LoadSave()

Initialize()

Avoid vague names:

DoStuff()

Handle()

Execute()

Process()

---

# VARIABLES

Private fields:

camelCase

Example:

inventorySlots

currentCrop

Public properties:

PascalCase

Example:

InventorySlots

CurrentCrop

---

# CONSTANTS

Constants use PascalCase.

Example:

MaxInventorySize

DefaultMoveSpeed

Avoid ALL_CAPS.

---

# BOOLEANS

Boolean variables begin with:

Is

Has

Can

Should

Examples:

IsWatered

HasSeed

CanHarvest

ShouldSleep

---

# EVENTS

Events begin with On.

Examples:

OnCropHarvested

OnInventoryChanged

OnDayStarted

---

# ASYNC METHODS

Async methods end with Async.

Examples:

LoadGameAsync()

SaveGameAsync()

---

# SCRIPTABLEOBJECTS

Definition classes end with Definition.

Examples:

ItemDefinition

CropDefinition

NPCDefinition

---

# RUNTIME CLASSES

Mutable runtime objects end with Runtime.

Examples:

PlayerRuntime

CropRuntime

InventoryRuntime

---

# SAVE DATA

Serializable save objects end with SaveData.

Examples:

PlayerSaveData

CropSaveData

InventorySaveData

---

# VIEW CLASSES

Presentation classes end with View.

Examples:

CropView

NPCView

PlayerView

InventoryView

---

# CONTROLLERS

Controllers coordinate Presentation.

Examples:

CameraController

InputController

UIController

Controllers should not own gameplay logic.

---

# SYSTEMS

Reusable systems end with System.

Examples:

TimeSystem

BehaviorSystem

InteractionSystem

---

# MANAGERS

Avoid creating new Manager classes.

Prefer:

System

Service

Controller

Runtime

Definition

Manager is reserved for legacy compatibility only.

---

# IDS

IDs use uppercase with underscores.

Examples:

ITEM_TURNIP_SEED

NPC_BLACKSMITH

CROP_CARROT

QUEST_INTRO_001

IDs are immutable.

---

# LOCALIZATION KEYS

Localization keys use lowercase with dots.

Examples:

item.turnip_seed.name

crop.carrot.description

npc.blacksmith.greeting

---

# AI REQUIREMENTS

AI coding agents must:

- Follow these conventions without exception.
- Rename generated identifiers before writing code if they violate this document.
- Never invent inconsistent suffixes.
- Prefer descriptive names over short names.

---

# ACCEPTANCE CRITERIA

The Naming Convention is complete when:

- Source code uses one consistent style.
- Assets follow the same naming rules.
- IDs remain stable.
- AI-generated code matches existing code automatically.

---

# CHANGE POLICY

Changes require:

Architecture Review

Human Approval

---

# END OF DOCUMENT