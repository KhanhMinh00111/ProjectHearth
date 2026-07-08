# UI SYSTEM

Document ID: SYS-018

Version: 1.0.0

Status: Production Specification

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD


---

# PURPOSE

The UI System manages all player-facing interface elements in Project Hearth.

The system provides visual feedback and player interaction with gameplay systems.

The UI System does not contain gameplay logic.


---

# DESIGN PHILOSOPHY

UI is a presentation layer.

Gameplay systems own game state.

UI displays information and sends player requests through existing systems.


Architecture:


```
Gameplay Systems

        |

        ▼

Events / Commands

        |

        ▼

UISystem

        |

        ▼

UI Views
```


---

# RESPONSIBILITIES


UISystem manages:

- UI lifecycle.
- Screen visibility.
- UI navigation.
- Connecting views with events.
- Player interface feedback.


---

# NON-RESPONSIBILITIES


UISystem does not:

- Calculate gameplay.
- Store player state.
- Modify inventory directly.
- Manage economy.
- Control NPC behavior.


---

# UI ARCHITECTURE


UI consists of:


```
UISystem

    |

    ├── HUDView

    ├── InventoryView

    ├── DialogueView

    ├── MenuView

    └── ScheduleView

```


---

# HUD


HUD displays:


Required:


Current Gold


Current Time


Current Day


Player Status



---

# INVENTORY UI


Inventory UI displays:


- Item list.
- Quantity.
- Selected item.
- Item information.


Inventory UI receives data from InventorySystem.


---

# DIALOGUE UI


Dialogue UI displays:


- Speaker name.
- Portrait.
- Dialogue text.
- Continue button.


Dialogue content comes from DialogueSystem events.


---

# MENU UI


Version 1.0:


Contains:


Save


Load


Settings


Exit



---

# SCHEDULE UI


Schedule UI is the foundation of automation gameplay.


Version 1.0:


Display:


Current routine


Tasks


Time slots



Future versions:


Editing schedule


Priority settings


Automation planning



---

# UI COMMUNICATION


UI receives events:


Examples:


OnGoldChanged

↓

HUD Update



OnInventoryChanged

↓

Inventory Refresh



OnDialogueStarted

↓

Open Dialogue Window



---

# PUBLIC API


## Open UI


```
OpenUI(
UIType
)
```



---


## Close UI


```
CloseUI(
UIType
)
```



---


## Show Message


```
ShowNotification(
Message
)
```



---

# EVENTS


UISystem publishes:


OnUIOpened


OnUIClosed


OnButtonClicked



---

# INPUT


UI receives input through Unity Input System.


Gameplay input and UI input must remain separated.


---

# SAVE SUPPORT


UI does not save data.


Save buttons request:


SaveSystem.Save()


Load buttons request:


SaveSystem.Load()



---

# PERFORMANCE


Requirements:


- UI updates only when data changes.
- Avoid unnecessary rebuilding.
- Avoid continuous polling.



---

# ERROR HANDLING


Handle:


Missing UI reference


Invalid UI state


Missing localization


Duplicate UI instance



---

# FUTURE EXTENSIONS


Not included:


- Map UI

- Quest UI

- Skill UI

- Relationship UI

- Advanced Settings

- Controller Navigation



---

# IMPLEMENTATION CHECKLIST


## Core UI


□ Create UISystem

□ Create UI Manager

□ Create UI Event Handling



---

## Views


□ Create HUDView

□ Create InventoryView

□ Create DialogueView

□ Create MenuView

□ Create ScheduleView



---

## Integration


□ Connect InventorySystem

□ Connect EconomySystem

□ Connect TimeSystem

□ Connect DialogueSystem

□ Connect SaveSystem



---

## Testing


□ HUD updates correctly

□ Inventory displays items

□ Dialogue displays text

□ Save button works

□ Load button works



---

# ACCEPTANCE CRITERIA


UISystem is complete when:


- Player can understand game state.
- Player can access inventory.
- Player can see money and time.
- Player can interact with dialogue.
- UI remains independent from gameplay logic.


---

# CHANGE POLICY


Changes require:

Gameplay Review

Human Approval


---

# END OF DOCUMENT