# AI CONTEXT

Document ID: AI-001

Version: 1.1.0

Status: Active Project Context

Owner: Project Hearth Team

Last Updated: YYYY-MM-DD


---

# PROJECT IDENTITY


Project Name:

```
Project Hearth
```


Genre:

```
Cozy Automation Farming Simulation
```


Core Fantasy:

```
A relaxing farming world where the player designs routines
and the character autonomously lives and works.
```


Main Inspiration:

```
Cozy farming simulation games

Life simulation games

Automation systems
```


---

# PROJECT GOAL


Create a game where:


The player does not need to constantly control the character.


Instead:


```
Player creates intention

        ↓

Character follows routine

        ↓

World continues living
```


The game should be enjoyable while:

- Working.
- Studying.
- Relaxing.
- Watching the simulation.


---

# CURRENT PROJECT PHASE


Current Phase:

```
Pre-Implementation Complete
```


Status:

```
Architecture and Documentation Phase Completed
```


Next Phase:

```
Unity Implementation Phase
```



---

# COMPLETED DOCUMENTATION


## Foundation


Completed:


```
FOUNDATION.md

GAME_VISION.md

PROJECT_ARCHITECTURE.md

DATA_ARCHITECTURE.md

DOMAIN_MODEL.md

TECHNOLOGY_DECISIONS.md
```



---

## AI Guidelines


Completed:


```
AI_CONTEXT.md

AI_CONSTITUTION.md

AI_BOOT_PROCESS.md

AI_DECISION_MODEL.md

AssetBible.md
```



---

## Architecture


Completed:


```
UnityArchitecture.md

NamingConvention.md

FolderStructure.md

CODING_STANDARD.md

SYSTEM_DEPENDENCY.md

IMPLEMENTATION_ROADMAP.md

UNITY_SETUP.md

FIRST_VERTICAL_SLICE.md
```



---

## Gameplay


Completed:


```
CoreGameplay.md
```



---

## Gameplay Systems


Completed:


```
TimeSystem.md

ScheduleSystem.md

TaskSystem.md

BehaviorSystem.md

RoutineSystem.md

PlayerSystem.md

MovementSystem.md

InteractionSystem.md

FarmSystem.md

TileSystem.md

ItemSystem.md

InventorySystem.md

CropSystem.md

EconomySystem.md

NPCSystem.md

DialogueSystem.md

SaveSystem.md

UISystem.md

AutomationExecutor.md
```



---

# CURRENT ARCHITECTURE SUMMARY


Project Hearth uses layered architecture:


```
Presentation Layer

        ↓

Gameplay Layer

        ↓

Domain Layer

        ↓

Core Layer
```


Dependency direction:

```
Higher Layer

     ↓

Lower Layer
```


Lower layers must never depend on higher layers.


---

# CORE GAME LOOP


Current defined gameplay loop:


```
Player creates schedule

        ↓

Schedule generates tasks

        ↓

Task becomes executable action

        ↓

AutomationExecutor executes actions

        ↓

Gameplay systems modify world

        ↓

SaveSystem stores progress
```



---

# FIRST VERTICAL SLICE SCOPE


The first playable version includes:


## Player


```
Movement

Interaction
```


## World


```
Small Farm

Tiles

Objects
```


## Farming


```
Plant

Grow

Harvest

Sell
```


## Automation


```
Schedule

Task

Routine

Behavior

Execution
```


## UI


```
HUD

Inventory

Schedule View

Dialogue
```



---

# EXCLUDED FEATURES


Do not implement:


```
Combat

Multiplayer

Large World

Advanced NPC Relationship

Quest System

Crafting

Animal System

Weather

Procedural Generation

Machine Learning AI
```


until MVP is completed.


---

# IMPLEMENTATION ORDER


AI must follow:


```
Phase 1

Unity Project Setup


↓

Phase 2

Core Runtime


↓

Phase 3

Player Systems


↓

Phase 4

World Systems


↓

Phase 5

Farming Loop


↓

Phase 6

Automation Systems


↓

Phase 7

UI


↓

Phase 8

Content Expansion
```



---

# CURRENT DEVELOPMENT STATUS


Documentation:

```
100% Complete for MVP Architecture
```


Code:

```
0% Implemented
```


Unity Project:

```
Not Started
```


---

# NEXT ACTION


The next task is:


```
Begin Unity Implementation
```


First implementation target:


```
Project Setup

↓

Folder Structure

↓

Assembly Definitions

↓

Core Runtime
```



---

# AI WORKING RULES


Before writing code:


AI must read:


```
FOUNDATION.md

PROJECT_ARCHITECTURE.md

SYSTEM_DEPENDENCY.md

IMPLEMENTATION_ROADMAP.md

FIRST_VERTICAL_SLICE.md

CODING_STANDARD.md
```



AI must:


- Follow architecture.
- Implement only current milestone.
- Avoid adding features.
- Avoid unnecessary refactoring.
- Update documentation when architecture changes.


---

# CURRENT CONVERSATION CHECKPOINT


The project has completed:

```
Planning Phase

Architecture Phase

Documentation Phase
```


The project is ready to enter:


```
Implementation Phase
```



Resume point:


```
Start Unity Project Setup
```



---

# END OF DOCUMENT