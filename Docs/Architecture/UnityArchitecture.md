# UNITY ARCHITECTURE

Document ID: AI-003

Version: 1.0.0

Status: Frozen

Owner: Technical Design

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the architectural rules for all Unity code in Project Hearth.

Every AI coding agent and developer must follow these rules when generating gameplay code.

Architectural consistency is more important than implementation speed.

---

# DESIGN GOALS

The architecture must be:

- Modular
- Deterministic
- Testable
- Data-driven
- Event-driven
- Easy to extend
- Easy to refactor
- AI-friendly

---

# ARCHITECTURE OVERVIEW

Project Hearth consists of five logical layers.

Presentation

↓

Gameplay

↓

Systems

↓

Core

↓

Unity Engine

Dependencies always flow downward.

Lower layers never depend on higher layers.

---

# LAYER RESPONSIBILITIES

## Presentation

Responsible for:

- MonoBehaviours
- UI
- Animation
- Audio
- Visual Effects
- Camera

Presentation never contains gameplay logic.

---

## Gameplay

Responsible for:

- Farm
- Crop
- Inventory
- NPC
- Economy
- Dialogue

Gameplay coordinates game features.

Gameplay never communicates directly with Presentation.

---

## Systems

Reusable services.

Examples:

Time

Movement

Interaction

Behavior

Schedule

Task

Systems must remain reusable.

---

## Core

Contains generic infrastructure.

Examples:

EventBus

Save Framework

Logger

Bootstrap

Utilities

Core must never depend on gameplay.

---

# MONOBEHAVIOUR RULES

MonoBehaviour should be used only when Unity requires it.

Allowed:

- Rendering
- Physics callbacks
- UI
- Animation
- Audio
- Scene references

Forbidden:

- Business logic
- Save logic
- Inventory logic
- Crop logic

---

# PURE C# RULES

Gameplay logic should prefer pure C# classes.

Advantages:

- Unit testable
- Faster iteration
- Less coupling
- Easier AI generation

---

# SCRIPTABLEOBJECT RULES

ScriptableObjects contain immutable configuration only.

Never store:

- Runtime state
- Player progress
- Current quantities
- Scene references

ScriptableObjects define data, not behavior.

---

# DEPENDENCY DIRECTION

Allowed:

Presentation

↓

Gameplay

↓

Systems

↓

Core

Forbidden:

Core → Gameplay

Core → Presentation

Systems → Presentation

Definitions → Runtime

Circular dependencies are prohibited.

---

# EVENT ARCHITECTURE

Systems communicate through events whenever possible.

Preferred:

Publisher

↓

EventBus

↓

Subscriber

Avoid direct references unless ownership is explicit.

---

# SERVICE ACCESS

Reusable services should be accessed through interfaces.

Avoid global static access except for Bootstrap.

Future migration to Dependency Injection should remain possible.

---

# SINGLETON POLICY

Singletons are discouraged.

Allowed only for:

- Bootstrap
- Application Configuration

Gameplay systems must never be implemented as global Singletons.

---

# UPDATE POLICY

Avoid Update() whenever possible.

Prefer:

Events

Timers

Coroutines (only when appropriate)

State machines

Central schedulers

Update() should exist only when continuous processing is required.

---

# SCENE MANAGEMENT

Version 1.0 scenes:

Bootstrap

↓

Main Menu

↓

Gameplay

↓

Loading (optional)

Bootstrap initializes services before loading gameplay.

---

# BOOTSTRAP FLOW

Application Start

↓

Bootstrap

↓

Load Definitions

↓

Initialize Core

↓

Initialize Systems

↓

Initialize Gameplay

↓

Load Save

↓

Enter Gameplay

Initialization order must remain deterministic.

---

# PREFAB RESPONSIBILITIES

Prefabs contain:

Visuals

References

Animation

Audio

Never gameplay state.

---

# SAVE ARCHITECTURE

Gameplay systems expose save data.

SaveSystem serializes data.

Systems never write directly to disk.

---

# ERROR HANDLING

Fail fast during initialization.

Recover gracefully during gameplay whenever possible.

Never ignore exceptions silently.

---

# TESTABILITY

Gameplay code should support unit testing.

Avoid hidden dependencies.

Favor constructor injection for pure C# classes.

---

# PERFORMANCE

Avoid:

Frequent allocations

Reflection

FindObjectOfType

GetComponent in loops

Repeated LINQ allocations

Prefer:

Caching

Object pooling

Events

Deterministic updates

---

# CODE GENERATION RULES

AI coding agents must:

Generate small focused classes.

Avoid God Objects.

Prefer composition over inheritance.

Prefer interfaces over concrete dependencies.

Never duplicate existing logic.

Follow CodingStandard.md.

Follow FolderStructure.md.

Follow AssetBible.md.

---

# ACCEPTANCE CRITERIA

The Unity Architecture is complete when:

- Layer boundaries are respected.
- Gameplay is data-driven.
- Systems remain reusable.
- AI-generated code follows the same structure.
- Runtime behavior is deterministic.

---

# CHANGE POLICY

Changes require:

Architecture Review

Human Approval

---

# END OF DOCUMENT