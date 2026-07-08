# UNITY SETUP

Document ID: ARCH-003

Version: 1.0.0

Status: Production Specification

Owner: Project Architecture Team

Last Updated: YYYY-MM-DD


---

# PURPOSE

This document defines the initial Unity project setup requirements for Project Hearth.

The goal is to create a stable development environment before gameplay implementation begins.


---

# UNITY VERSION


Recommended:


```
Unity 6 LTS
```


Reason:


- Long-term support.
- Improved performance.
- Modern rendering pipeline.
- Better tooling support.


---

# PROJECT TYPE


Project:

```
2D Simulation Game
```


Genre:

```
Cozy Farming Automation Simulation
```


---

# RENDER PIPELINE


Required:


```
Universal Render Pipeline (URP)
```


Reason:


- Better lighting control.
- Pixel art compatibility.
- Future scalability.


---

# PROJECT SETTINGS


## Color Space


Use:


```
Linear
```


---

## Physics


Use:


```
2D Physics
```


---

## Input System


Required:


```
Unity Input System Package
```


Do not use legacy Input Manager.


---

# FOLDER STRUCTURE


Unity Assets structure:


```
Assets

├── Scripts
│
├── Data
│
├── Definitions
│
├── Prefabs
│
├── Scenes
│
├── Sprites
│
├── Audio
│
├── UI
│
├── Materials
│
└── Resources
```


---

# SCRIPT STRUCTURE


```
Scripts

├── Core

├── Systems

├── Gameplay

├── Runtime

├── Presentation

├── Data

└── Utilities
```


---

# ASSEMBLY DEFINITIONS


Create:


```
ProjectHearth.Core

ProjectHearth.Systems

ProjectHearth.Gameplay

ProjectHearth.Presentation

ProjectHearth.Editor
```


Dependency:


```
Presentation

↓

Gameplay

↓

Systems

↓

Core
```


---

# SCENE STRUCTURE


Initial scenes:


```
Scenes

├── Bootstrap.unity

├── MainMenu.unity

└── GameWorld.unity
```


---

# BOOTSTRAP SCENE


Bootstrap initializes:


```
Event System

Time System

Save System

Data System

Game Manager
```


No gameplay objects should exist here.


---

# GAME WORLD SCENE


Contains:


```
World

Player

NPCs

Environment

Gameplay Objects
```


---

# DATA CONFIGURATION


Use:


```
ScriptableObject
```


For:


```
Items

Crops

NPC Definitions

Dialogue Data

Tasks

Actions
```


---

# PREFAB RULES


Every reusable object must be a prefab.


Examples:


```
Player.prefab

NPC.prefab

Crop.prefab

InteractableObject.prefab
```


---

# CODE ORGANIZATION RULES


Scripts must follow:


```
One class per file

File name matches class name

No unrelated responsibilities
```


---

# REQUIRED PACKAGES


Initial packages:


```
Input System

Cinemachine

TextMeshPro

2D Tilemap
```


Optional:


```
Addressables

Localization
```


---

# VERSION CONTROL SETUP


Repository must include:


```
Assets

Packages

ProjectSettings

Docs

Framework
```


Ignore:


```
Library

Temp

Logs

Obj
```


---

# DEVELOPMENT ENVIRONMENT


Required tools:


```
Unity Editor

Visual Studio / VS Code

Git

AI Coding Assistant
```


---

# INITIAL IMPLEMENTATION ORDER


After setup:


```
1. Create Bootstrap Scene


2. Create Core Systems


3. Create Event System


4. Create TimeSystem


5. Create SaveSystem


6. Create World Systems
```


---

# AI DEVELOPMENT RULES


Before generating code AI must verify:


```
Unity version

Folder structure

Assembly dependencies

System dependency rules

Coding standards
```


AI must not:


```
Create scripts outside defined folders

Create MonoBehaviours without purpose

Mix UI and gameplay logic

Skip architecture documents
```


---

# SETUP ACCEPTANCE CRITERIA


Unity setup is complete when:


- Project opens successfully.
- Folder structure exists.
- Packages are installed.
- Assembly definitions compile.
- Bootstrap scene runs.
- Version control is configured.


---

# CHANGE POLICY


Changes require:


Architecture Review

Compatibility Check

Human Approval


---

# END OF DOCUMENT