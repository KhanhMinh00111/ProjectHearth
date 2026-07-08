# FIRST VERTICAL SLICE

Document ID: ARCH-004

Version: 1.0.0

Status: Production Specification

Owner: Project Architecture Team

Last Updated: YYYY-MM-DD


---

# PURPOSE

This document defines the scope of the first playable version of Project Hearth.

The purpose of the first vertical slice is to validate the core gameplay fantasy:

> The player creates a simple routine and the character can autonomously perform daily activities.

The first vertical slice must prioritize:

- Complete gameplay loop.
- Stable architecture.
- Minimal required content.
- Fast iteration.


---

# DEVELOPMENT PRINCIPLE


The first version is not the final game.

The goal is to prove:


```
Player Input

      |

      ▼

Schedule Creation

      |

      ▼

Task Generation

      |

      ▼

Character Automation

      |

      ▼

Gameplay Result
```


Do not build unnecessary systems before this loop works.


---

# VERTICAL SLICE GOAL


The player should be able to:


1. Enter the game.

2. Control the character.

3. Own a small farm area.

4. Plant crops.

5. Wait for time progression.

6. Harvest crops.

7. Earn money.

8. Create an automated schedule.

9. Watch the character perform tasks automatically.



---

# INCLUDED SYSTEMS


## Core Systems


Required:


```
Event System

TimeSystem

SaveSystem
```



---

## Player Systems


Required:


```
PlayerSystem

MovementSystem

InteractionSystem
```



---

## World Systems


Required:


```
TileSystem

FarmSystem
```



---

## Farming Systems


Required:


```
ItemSystem

InventorySystem

CropSystem

EconomySystem
```



---

## Automation Systems


Required:


```
ScheduleSystem

TaskSystem

RoutineSystem

BehaviorSystem

AutomationExecutor
```



---

## Presentation Systems


Required:


```
UISystem
```



---

# NOT INCLUDED


The following are intentionally excluded:


```
Advanced NPC Relationship

Quest System

Combat

Crafting

Building System

Large World

Multiplayer

Complex AI

Procedural Generation

Animal System

Weather System
```



These features may be added after MVP completion.


---

# PLAYER EXPERIENCE FLOW


The first playable loop:


```
Start Game

↓

Spawn Player

↓

Move Around Farm

↓

Interact With Tile

↓

Plant Seed

↓

Advance Time

↓

Crop Growth

↓

Harvest

↓

Receive Money

↓

Create Schedule

↓

Automation Executes Tasks

↓

Repeat
```



---

# INITIAL CONTENT


## Crops


Only:


```
Turnip
```


Reason:


- Simple growth cycle.
- Fast testing.
- Minimal balancing.



Future crops will reuse the same system.



---

## Items


Required:


```
Seed

Crop

Money
```



---

## World


Required:


```
Small Farm Map

Farm Tiles

Player Spawn

Storage Area
```



---

## NPC


Version 1.0:


One NPC only.


Purpose:


- Test interaction.
- Test dialogue system.


---

# AUTOMATION FEATURES


Version 1.0 automation:


Supported:


```
Move

Plant

Water

Harvest

Store Item

Wait
```



Not supported:


```
Dynamic Planning

Optimization

Learning

Personality
```



---

# UI REQUIREMENTS


Required:


## HUD


Display:


```
Current Time

Current Day

Money
```



## Inventory UI


Display:


```
Items

Quantity
```



## Schedule UI


Display:


```
Task List

Execution Order

Current Action
```



## Dialogue UI


Display:


```
NPC Name

Dialogue Text
```



---

# SAVE REQUIREMENTS


The first version must save:


```
Player Position

Current Day

Current Time

Inventory

Money

Crop State

Schedule
```



---

# IMPLEMENTATION ORDER


Development order:


## Step 1

Project Setup


```
Unity Setup

Folder Structure

Packages

Assembly Definitions
```



---

## Step 2

Core Runtime


```
Event System

TimeSystem

SaveSystem
```



---

## Step 3

Player


```
PlayerSystem

MovementSystem

InteractionSystem
```



---

## Step 4

World


```
TileSystem

FarmSystem
```



---

## Step 5

Farming Loop


```
ItemSystem

InventorySystem

CropSystem

EconomySystem
```



---

## Step 6

Automation


```
ScheduleSystem

TaskSystem

RoutineSystem

BehaviorSystem

AutomationExecutor
```



---

## Step 7

UI


```
UISystem
```



---

# CODE GENERATION RULES FOR AI


AI must:


- Implement only included features.
- Complete one system before starting another.
- Write tests after major systems.
- Update documentation after changes.
- Follow dependency order.



AI must not:


- Add extra mechanics.
- Refactor architecture without approval.
- Create placeholder systems without purpose.
- Build content before systems are stable.



---

# ACCEPTANCE CRITERIA


The first vertical slice is complete when:


Player can:


```
Move

Farm

Harvest

Earn Money

Create Schedule

Observe Automation
```



The game must demonstrate:


```
A character living according to a planned routine.
```



---

# SUCCESS METRIC


The vertical slice succeeds if:


A player can leave the character running and understand:


"What is my character doing and why?"



---

# AFTER VERTICAL SLICE


Only after this milestone may development continue into:


```
More Crops

More NPCs

More Activities

More Automation Rules

More World Content
```



---

# CHANGE POLICY


Changes require:


Feature Evaluation

Scope Review

Human Approval



---

# END OF DOCUMENT