# FOLDER STRUCTURE

Document ID: AI-002

Version: 1.0.0

Status: Frozen

Owner: Technical Design

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the official directory structure of Project Hearth.

All source code, assets, data, scenes, and editor tools must follow this structure.

No AI agent or developer may create arbitrary folders.

The repository structure is considered part of the architecture.

---

# DESIGN PHILOSOPHY

Folder organization reflects architecture.

Folders should represent responsibilities rather than file types.

Every file should have one obvious location.

---

# TOP-LEVEL STRUCTURE

Project Hearth/

Docs/

Game/

Tools/

Build/

External/

Only these top-level directories are allowed.

---

# DOCS

The Docs directory contains all project documentation.

Docs/

Foundation/

Architecture/

Gameplay/

Systems/

AI/

Art/

Roadmap/

MeetingNotes/

No source code is stored inside Docs.

---

# GAME

The Game directory contains all Unity project content.

Game/

Assets/

Packages/

ProjectSettings/

UserSettings/

---

# ASSETS

Assets/

Art/

Audio/

Definitions/

Editor/

Materials/

Plugins/

Prefabs/

Resources/

Scenes/

Scripts/

Settings/

Shaders/

StreamingAssets/

UI/

Addressables/

Tests/

---

# SCRIPTS

Scripts/

Core/

Gameplay/

Systems/

Runtime/

Presentation/

Data/

Utilities/

Extensions/

Editor/

Tests/

No gameplay code may exist outside Scripts.

---

# CORE

Contains shared engine-level code.

Examples:

Event Bus

Dependency Injection

Service Locator

Game Bootstrap

Core Utilities

Core code must never depend on gameplay modules.

---

# GAMEPLAY

Contains gameplay-specific modules.

Examples:

Farm

Crop

Inventory

NPC

Economy

Dialogue

Each gameplay module owns its own folder.

---

# SYSTEMS

Contains reusable systems.

Examples:

Time

Schedule

Behavior

Movement

Interaction

Systems remain independent.

---

# RUNTIME

Contains runtime state classes.

Examples:

CropRuntime

InventoryRuntime

PlayerRuntime

Runtime classes contain mutable state.

---

# PRESENTATION

Contains view logic.

Examples:

MonoBehaviours

Animations

Visual Effects

Audio Controllers

Presentation never owns gameplay logic.

---

# DATA

Contains data utilities.

Examples:

Database Loaders

Definition Validators

Serialization

Importers

Data Migration

---

# DEFINITIONS

Contains ScriptableObject assets.

Definitions/

Items/

Crops/

NPCs/

Buildings/

Recipes/

Weather/

Dialogue/

One folder per Definition type.

---

# PREFABS

Prefabs/

Characters/

Buildings/

Props/

Effects/

UI/

Environment/

---

# SCENES

Scenes/

Bootstrap/

MainMenu/

Gameplay/

Testing/

Sandbox/

Prototype/

Bootstrap must always load first.

---

# ART

Art/

Sprites/

Tiles/

Portraits/

Animations/

Concept/

UI/

Marketing/

Art assets should never be mixed with gameplay scripts.

---

# AUDIO

Audio/

Music/

Ambience/

SFX/

Voices/

UI/

---

# RESOURCES

Resources/

Contains only assets that must be loaded through Unity Resources.

Avoid using Resources unless absolutely necessary.

---

# ADDRESSABLES

Preferred runtime asset loading solution.

New gameplay assets should use Addressables whenever practical.

---

# EDITOR

Contains Unity editor tooling.

Never included in runtime builds.

---

# TESTS

Tests/

Unit/

Integration/

Performance/

Gameplay/

Testing code must never be referenced by runtime code.

---

# DEPENDENCY RULES

Allowed dependencies:

Presentation

↓

Gameplay

↓

Systems

↓

Core

Forbidden dependencies:

Core → Gameplay

Core → Presentation

Runtime → Presentation

Definitions → Runtime

Presentation → Save Data

Circular dependencies are prohibited.

---

# FORBIDDEN FOLDERS

The following folder names are prohibited:

New Folder

Scripts2

TempScripts

Misc

Other

Backup

Old

Final

Final2

Test123

---

# AI REQUIREMENTS

AI coding agents must:

Never invent new root folders.

Always place files into existing architecture.

Prefer extending existing modules.

Avoid duplicate folder names.

Request human approval before introducing new top-level directories.

---

# ACCEPTANCE CRITERIA

The Folder Structure is complete when:

Every file has one correct location.

Duplicate folder purposes are eliminated.

Architecture remains scalable.

AI-generated code follows the same structure.

---

# CHANGE POLICY

Changes require:

Architecture Review

Human Approval

---

# END OF DOCUMENT