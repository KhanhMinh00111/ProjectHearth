# NPC SYSTEM

Document ID: SYS-015

Version: 1.0.0

Status: Production Specification

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD


---

# PURPOSE

The NPC System manages non-player characters in Project Hearth.

The system creates living characters that exist in the game world.

NPCs provide:

- World atmosphere.
- Basic interaction.
- Simple daily movement.
- Social foundation.

The NPC System does not manage complex quests, romance, or advanced relationships.


---

# DESIGN PHILOSOPHY

NPCs are schedule-driven entities.

They do not require complex autonomous AI.

Their behavior is defined by:

NPC Definition

↓

Schedule

↓

Task

↓

Movement

↓

Interaction


---

# ARCHITECTURE


```
NPCDefinition

      |

      v

NPCRuntime

      |

      v

NPCView
```


---

# RESPONSIBILITIES

NPC System manages:

- NPC creation.
- NPC state.
- NPC location.
- NPC activity.
- NPC interaction.


---

# NON-RESPONSIBILITIES

NPC System does not manage:

- Player movement.
- Dialogue content.
- Quests.
- Economy.
- Friendship rewards.
- Save files directly.


---

# NPC DEFINITION


NPCDefinition contains immutable data.


Required fields:


## Identity


NPC ID


Example:

```
NPC_BLACKSMITH
```


Display Name


Localization Key



---

## Visual Data


Portrait


Sprite


Animation Reference



---

## World Data


Home Location


Default Spawn Position



---

## Schedule Reference


Default Daily Routine ID



---

# NPC RUNTIME


NPCRuntime contains mutable state.


Fields:


NPC ID


Current Position


Current Activity


Current Schedule Task


Friendship Level


Is Available For Interaction



---

# NPC STATES


NPC lifecycle:


```
Idle

↓

Moving

↓

Performing Task

↓

Available

↓

Sleeping
```



---

# DAILY ROUTINE


NPCs follow predefined routines.


Example:


Morning:

Home


↓

Workshop


↓

Town Square


↓

Home



---

# MOVEMENT


NPC movement uses:

MovementSystem


NPCSystem only provides destination.


Flow:


NPC Task

↓

Movement Request

↓

MovementSystem

↓

NPC Arrives



---

# INTERACTION


Player interaction flow:


Player

↓

InteractionSystem

↓

NPCSystem

↓

DialogueSystem



NPCSystem provides NPC information.

DialogueSystem provides conversation.



---

# PUBLIC API


## Spawn NPC


```
SpawnNPC(
NPCID
)
```


Creates runtime NPC.



---

## Move NPC


```
MoveNPC(
NPCID,
Position
)
```


Requests movement.



---

## Get NPC


```
GetNPC(
NPCID
)
```


Returns NPCRuntime.



---

## Interact NPC


```
InteractNPC(
NPCID
)
```


Starts interaction flow.



---

# EVENTS


## OnNPCSpawned


Payload:

NPC ID



---

## OnNPCMoved


Payload:

NPC ID

Position



---

## OnNPCInteraction


Payload:

NPC ID



---

## OnNPCScheduleChanged


Payload:

NPC ID

Task ID



---

# SAVE DATA


NPCSaveData contains:


NPC ID


Position


Friendship Level


Current State



---

# PERFORMANCE


Requirements:


Support:

100 NPCs


No per-frame AI calculation.


NPC updates are event driven.



---

# ERROR HANDLING


Reject:


Invalid NPC ID


Invalid position


Missing schedule


Duplicate NPC instance



---

# FUTURE EXTENSIONS


Not included:


- Romance

- Marriage

- Gift system

- Quest system

- Festival system

- Advanced AI

- Dynamic personality



---

# IMPLEMENTATION CHECKLIST


## Data Layer

□ Create NPCDefinition

□ Create NPCRuntime

□ Create NPCSaveData



---

## Gameplay Layer


□ Implement NPCSystem


□ Spawn NPC


□ Track NPC state


□ Connect schedule



---

## Integration


□ Connect MovementSystem

□ Connect InteractionSystem

□ Connect DialogueSystem



---

## Testing


□ NPC spawns correctly

□ NPC follows schedule

□ NPC moves correctly

□ Player can interact

□ NPC state saves correctly



---

# ACCEPTANCE CRITERIA


NPC System is complete when:


- NPCs exist in the world.
- NPCs follow basic schedules.
- NPCs can be interacted with.
- NPC state can be saved.
- No complex AI is required.
- System remains expandable.


---

# CHANGE POLICY


Changes require:

Gameplay Review

Human Approval


---

# END OF DOCUMENT