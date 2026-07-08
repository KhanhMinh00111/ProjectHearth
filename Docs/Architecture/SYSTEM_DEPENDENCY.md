# SYSTEM DEPENDENCY

Document ID: ARCH-001

Version: 1.0.0

Status: Production Specification

Owner: Architecture Team

Last Updated: YYYY-MM-DD


---

# PURPOSE

This document defines the dependency rules, communication rules, and initialization order of all Project Hearth systems.

The goal is to maintain a scalable architecture where systems remain independent and easy to extend.


---

# ARCHITECTURE PRINCIPLE


Project Hearth follows layered architecture.


```
Presentation Layer

        |

        ▼

Gameplay Layer

        |

        ▼

Domain Layer

        |

        ▼

Core Layer
```


Dependencies must always flow downward.

Higher layers may depend on lower layers.

Lower layers must never depend on higher layers.


---

# SYSTEM LAYERS


## CORE LAYER


Core systems provide fundamental functionality.


Systems:


```
TimeSystem

Event System

SaveSystem

Data System

Configuration System
```


Rules:


- Core systems cannot depend on gameplay systems.
- Core systems cannot depend on UI.


---

# DOMAIN LAYER


Domain systems contain game rules.


Systems:


```
TileSystem

FarmSystem

CropSystem

ItemSystem

InventorySystem

EconomySystem
```


Rules:


- Domain systems may depend on Core.
- Domain systems cannot depend on UI.
- Domain systems cannot depend on Automation Executor.


---

# GAMEPLAY LAYER


Gameplay systems control actors and behaviors.


Systems:


```
PlayerSystem

NPCSystem

MovementSystem

InteractionSystem

ScheduleSystem

TaskSystem

RoutineSystem

BehaviorSystem

AutomationExecutor
```


Rules:


- Gameplay systems may depend on Domain.
- Gameplay systems may depend on Core.
- Gameplay systems cannot directly control UI.


---

# PRESENTATION LAYER


Presentation systems display information.


Systems:


```
UISystem

Dialogue UI

Inventory UI

HUD
```


Rules:


- UI may listen to gameplay events.
- UI cannot own gameplay logic.
- Gameplay systems cannot depend on UI.


---

# DEPENDENCY GRAPH


```
                 UISystem


                    ▲


                    |


        AutomationExecutor


                    ▲


                    |


 Schedule / Task / Routine / Behavior


                    ▲


                    |


 Player / NPC / Interaction / Movement


                    ▲


                    |


 Farm / Crop / Inventory / Economy


                    ▲


                    |


        Tile / Item / Data Systems


                    ▲


                    |


              Core Systems
```


---

# ALLOWED DEPENDENCIES


## PlayerSystem


Can access:


```
MovementSystem

InteractionSystem

InventorySystem

TimeSystem
```


Cannot access:


```
UISystem

SaveSystem Internals
```



---

## CropSystem


Can access:


```
TileSystem

InventorySystem

ItemSystem

TimeSystem
```


Cannot access:


```
NPCSystem

UISystem
```



---

## NPCSystem


Can access:


```
MovementSystem

InteractionSystem

DialogueSystem

TimeSystem
```


Cannot access:


```
CropSystem

InventorySystem Directly
```



---

## AutomationExecutor


Can access:


```
MovementSystem

InteractionSystem

FarmSystem

InventorySystem

NPCSystem
```


Cannot access:


```
UISystem

Save File
```



---

# COMMUNICATION RULES


Systems communicate using:


## Events


Example:


```
CropHarvestedEvent

InventoryChangedEvent

TimeChangedEvent

DialogueStartedEvent
```



---

## Interfaces


Example:


```
IInteractable

ISaveable

IAction
```



---

## Commands


Example:


```
MoveCommand

InteractCommand

ExecuteTaskCommand
```



---

# FORBIDDEN PATTERNS


## Circular Dependency


Forbidden:


```
System A

 ↓

System B

 ↓

System A
```



---

## Direct UI Access


Forbidden:


```
CropSystem

      |

      ▼

InventoryUI.Update()
```



---

## Global Singleton Abuse


Forbidden:


```
GameManager.Instance
    .Inventory
    .Player
    .NPC
```



---

# INITIALIZATION ORDER


Systems initialize in this order:


## Phase 1

Core


```
EventSystem

TimeSystem

SaveSystem

DataSystem
```



---

## Phase 2

World


```
TileSystem

FarmSystem
```



---

## Phase 3

Gameplay


```
ItemSystem

InventorySystem

CropSystem

EconomySystem
```



---

## Phase 4

Actors


```
PlayerSystem

NPCSystem

MovementSystem

InteractionSystem
```



---

## Phase 5

Automation


```
ScheduleSystem

TaskSystem

RoutineSystem

BehaviorSystem

AutomationExecutor
```



---

## Phase 6

Presentation


```
UISystem

Dialogue UI

HUD
```



---

# EVENT FLOW EXAMPLES


## Crop Harvest


```
Player

↓

InteractionSystem

↓

CropSystem

↓

CropHarvestedEvent

↓

InventorySystem

↓

InventoryChangedEvent

↓

UISystem
```



---

## NPC Dialogue


```
Player

↓

InteractionSystem

↓

NPCSystem

↓

DialogueSystem

↓

DialogueEvent

↓

UISystem
```



---

## Automation Task


```
ScheduleSystem

↓

TaskSystem

↓

AutomationExecutor

↓

Action

↓

Gameplay System

↓

Result Event
```



---

# AI IMPLEMENTATION RULES


Before creating a new system:


Check:

- Layer ownership.
- Allowed dependencies.
- Communication method.
- Initialization order.



New systems must define:


```
Purpose

Layer

Dependencies

Events

Public API
```



---

# ACCEPTANCE CRITERIA


Architecture is valid when:


- No circular dependencies exist.
- UI remains separated.
- Core systems remain reusable.
- Gameplay systems communicate through contracts.
- New features can be added without rewriting existing systems.



---

# CHANGE POLICY


Changes require:


Architecture Review

Dependency Review

Human Approval



---

# END OF DOCUMENT