# PROJECT ARCHITECTURE

Document ID: ARCH-002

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

Related Documents:
- DATA_ARCHITECTURE
- EVENT_ARCHITECTURE
- SAVE_ARCHITECTURE

---

# PURPOSE

This document defines the software architecture of Project Hearth.

It specifies the architectural layers, dependency rules, communication patterns, module boundaries, and implementation principles that govern the entire project.

All gameplay systems, technical systems, and future features must conform to this architecture.

This document is considered the single source of truth for software architecture.

---

# GOALS

The architecture is designed to achieve the following goals:

- High maintainability
- High scalability
- AI-friendly development
- Data-driven gameplay
- Engine isolation
- Modular systems
- Testable business logic
- Low coupling
- High cohesion

---

# NON-GOALS

This document does not define:

- Gameplay mechanics
- Art direction
- UI layout
- Audio design
- Balance values
- Story
- Dialogue

Those subjects belong to Specifications.

---

# ARCHITECTURAL STYLE

Project Hearth follows an adapted Clean Architecture designed specifically for Unity game development.

The architecture separates business logic from engine implementation while keeping development practical for a commercial indie game.

Business rules should remain independent from Unity whenever reasonably possible.

---

# SYSTEM OVERVIEW

```
                    Human Player
                         │
                         ▼
                Presentation Layer
                         │
                         ▼
                Application Layer
                         │
                         ▼
                   Domain Layer
                         │
                         ▼
              Infrastructure Layer
                         │
                         ▼
                   Unity Engine
```

---

# ARCHITECTURAL LAYERS

## 1. DOMAIN

Purpose

Contains all business rules.

Responsibilities

- Game rules
- Entities
- Value Objects
- Interfaces
- Domain Services
- Validation
- Core Logic

Must NOT contain

- MonoBehaviour
- GameObject
- Scene references
- Unity API
- UI logic
- Audio logic

Examples

- Crop
- Player
- Inventory
- NPC
- Relationship
- Weather
- Time
- Quest
- Economy
- Crafting

---

## 2. APPLICATION

Purpose

Coordinates gameplay use cases.

Responsibilities

- Commands
- Services
- Workflow orchestration
- Business coordination
- Validation
- Feature execution

Examples

- Plant Crop
- Harvest Crop
- Sleep
- Talk To NPC
- Buy Item
- Sell Item
- Craft Item
- Save Game
- Load Game

Application owns gameplay flow.

Application never owns rendering.

---

## 3. PRESENTATION

Purpose

Represents gameplay visually.

Responsibilities

- UI
- HUD
- Animation
- Camera
- Visual Effects
- Audio Triggers
- Input Adapters
- Player Feedback

Examples

- Inventory UI
- Dialogue Window
- Health Bar
- Tooltips
- Character Animator
- Tile Highlight
- Floating Text

Presentation contains Unity behaviours.

Presentation never owns gameplay rules.

---

## 4. INFRASTRUCTURE

Purpose

Provides technical services.

Responsibilities

- Save
- Loading
- Serialization
- Addressables
- Audio Backend
- Localization
- Configuration
- Logging
- Persistence

Examples

- JSON Save
- Save Repository
- Asset Loader
- Localization Provider
- Audio Manager

Infrastructure provides services.

Infrastructure does not define gameplay.

---

## 5. ENGINE

Purpose

Unity runtime.

Responsibilities

- Scene Management
- Physics
- Rendering
- Tilemap
- Lighting
- Animation Runtime
- Input Runtime
- Package Integration

Examples

- Unity Engine
- URP
- Cinemachine
- Input System
- Addressables

Engine is a platform.

Engine is not business logic.

---

# DEPENDENCY RULES

Allowed

Presentation

↓

Application

↓

Domain

↓

Infrastructure

↓

Engine

Forbidden

- Domain → Presentation
- Domain → Unity API
- Application → Presentation
- Engine → Domain
- Circular dependencies
- Cross-layer shortcuts

Dependencies always point downward.

---

# BOUNDED CONTEXTS

The project is divided into independent domains.

Current contexts

- Player
- Farm
- Inventory
- NPC
- Dialogue
- Relationship
- Time
- Weather
- Economy
- Crafting
- World
- Save
- UI
- Audio

Each context owns its own business rules.

Cross-context communication should occur only through contracts.

---

# COMMUNICATION MODEL

Preferred communication methods

- Interfaces
- Commands
- Events

Avoid

- Direct object references
- Global state
- Hidden dependencies

---

# EVENT MODEL

Publishers never know subscribers.

Subscribers never know publishers.

Communication flow

Publisher

↓

Event Bus

↓

Subscribers

This minimizes coupling.

---

# DATA FLOW

Configuration

↓

ScriptableObject

↓

Application

↓

Domain

↓

Presentation

↓

Player

Runtime data must never modify configuration assets.

---

# SAVE FLOW

Runtime State

↓

Save Service

↓

Serializer

↓

Storage

↓

Deserializer

↓

Runtime State

Saving is centralized.

Individual systems never write files directly.

---

# DEPENDENCY INJECTION

Dependency Injection Framework

VContainer

Preferred Injection

Constructor Injection

Allowed

- Constructor Injection
- Method Injection (special cases)

Avoid

- Service Locator
- Global Singleton
- Static dependencies

Composition Root initializes all services.

---

# SCRIPT ORGANIZATION

```
Scripts/

├── Domain/
├── Application/
├── Presentation/
├── Infrastructure/
├── Shared/
├── Tests/
└── Editor/
```

Feature folders exist inside architectural layers.

Example

```
Domain/
    Inventory/
    Player/
    NPC/

Application/
    Inventory/
    NPC/

Presentation/
    Inventory/
    NPC/

Infrastructure/
    Save/
    Audio/
```

---

# SHARED MODULE

Purpose

Reusable utilities.

Allowed

- Extensions
- Math
- Utilities
- Interfaces
- Constants
- Generic Helpers

Forbidden

- Gameplay Logic
- NPC Logic
- Farm Logic
- Quest Logic

---

# TESTABILITY

Requirements

- Domain must be fully testable without Unity.
- Application should be testable.
- Infrastructure should support integration tests.
- Presentation testing is optional.

Business logic must never require a running Unity scene.

---

# SCALABILITY

The architecture must support future expansion.

Examples

- More Crops
- More NPCs
- New Maps
- DLC
- Steam Deck
- Controller Support
- Localization
- Cloud Save
- Modding

Adding new content should require minimal architectural changes.

---

# ARCHITECTURAL INVARIANTS

The following statements must always remain true.

- Business logic does not depend on Unity.
- Dependencies always point downward.
- Gameplay is data-driven whenever practical.
- Configuration is externalized.
- Saving is centralized.
- Communication uses contracts.
- Architecture is layer-based.
- Every feature belongs to exactly one bounded context.

---

# SUCCESS CRITERIA

The architecture is considered successful when:

- New features integrate without architectural changes.
- New AI agents understand the project within one hour.
- Systems remain loosely coupled.
- Gameplay systems remain independent.
- Technical debt grows slowly.
- Documentation and implementation remain synchronized.

---

# CHANGE POLICY

This document is Frozen.

Architecture changes require:

- Architecture Decision Record (ADR)
- Technical Review
- Human Approval

No implementation may silently modify the architecture.

---

# END OF DOCUMENT