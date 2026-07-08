# CORE GAMEPLAY

Document ID: SPEC-002

Version: 1.0.0

Status: Frozen

Owner: Game Director

Last Updated: YYYY-MM-DD

Dependencies:
- SPEC-001 (Game Vision)

Related Documents:
- TimeSystem
- ScheduleSystem
- PlayerSystem
- FarmSystem
- CropSystem
- InventorySystem
- EconomySystem
- NPCSystem

---

# PURPOSE

This document defines the primary gameplay loop of Project Hearth.

It explains what the player does, how progression works, and how every core system interacts to create the intended experience.

Every gameplay system must support and reinforce this loop.

---

# GAMEPLAY SUMMARY

Project Hearth is an automation-first cozy farming simulation.

The player rarely performs repetitive actions manually.

Instead, the player designs routines, assigns priorities, manages resources, and continuously improves the efficiency of daily life.

Watching the world execute a well-designed plan is the primary source of enjoyment.

---

# CORE GAMEPLAY LOOP

The core gameplay loop is:

```

```
Plan Daily Schedule
        ↓
Character Executes Tasks
        ↓
Observe Results
        ↓
Collect Rewards
        ↓
Expand Farm
        ↓
Unlock New Options
        ↓
Improve Schedule
        ↓
Repeat
```

This loop must remain satisfying throughout the entire game.

---

# PLAYER ACTIVITIES

The player primarily spends time:

- Planning tomorrow's schedule
- Managing inventory
- Buying seeds
- Selling harvested crops
- Unlocking new tools
- Expanding the farm
- Talking to villagers
- Adjusting priorities
- Watching the simulation

The player rarely performs repetitive manual labor.

---

# DAILY LOOP

Every in-game day follows the same high-level structure.

Morning

- Wake up
- Review today's schedule
- Character begins automation

Daytime

- Execute planned tasks
- Interact with NPCs
- Farm activities
- Shopping if scheduled

Evening

- Return home
- Organize inventory
- Review progress

Night

- Sleep
- Save game
- Advance to next day

---

# PLAYER DECISIONS

The player makes strategic decisions, including:

- What crops to plant
- What tasks to prioritize
- How to spend money
- Which upgrades to purchase
- Which skills to unlock
- Which routines to optimize

Execution is handled by the character.

---

# PROGRESSION LOOP

Progression is based on:

Money

↓

Better Tools

↓

Higher Efficiency

↓

More Automation

↓

More Income

↓

More Freedom

Progression should reduce repetitive work instead of increasing it.

---

# RESOURCE LOOP

Resources include:

- Money
- Energy
- Time
- Seeds
- Crops
- Tools
- Friendship

Each resource should have a meaningful purpose.

---

# FAILURE PHILOSOPHY

Failure should be soft.

Examples:

- Missing a watering task delays growth.
- Forgetting to buy seeds delays income.
- Poor scheduling reduces efficiency.

Failure should never permanently punish the player.

---

# AUTOMATION PHILOSOPHY

Automation is available from the beginning.

Progression improves:

- Reliability
- Efficiency
- Flexibility

The player is rewarded for creating better schedules rather than performing faster actions.

---

# PLAYER INPUT

The player primarily interacts through:

- Schedule Editor
- Inventory
- Shop
- Build Menu
- Dialogue
- Settings

The player should spend more time planning than clicking.

---

# CORE SYSTEM INTERACTIONS

The gameplay loop depends on:

Time System

↓

Schedule System

↓

Player System

↓

Farm System

↓

Crop System

↓

Inventory System

↓

Economy System

↓

NPC System

↓

Save System

Each system has one clear responsibility.

---

# VERSION 1.0 FEATURE SET

Included:

- Daily schedule
- Automatic farming
- Three crops
- Three NPCs
- One village
- One shop
- Experience
- Money
- Basic upgrades
- Saving

Excluded:

- Combat
- Fishing
- Mining
- Multiplayer
- Pets
- Romance
- Weather disasters

---

# GAMEPLAY INVARIANTS

The following statements must always remain true:

- The player plans more than they control.
- Repetitive manual actions are minimized.
- Every upgrade improves automation.
- Daily routines are predictable.
- Progress increases player freedom.
- Watching the simulation is enjoyable.
- Optimization is more rewarding than micromanagement.

---

# SUCCESS CRITERIA

The gameplay is considered successful when:

- Players frequently refine their schedules.
- Watching automation remains satisfying.
- The core loop stays engaging after many in-game days.
- Progression feels meaningful.
- Complexity grows gradually without overwhelming the player.

---

# CHANGE POLICY

Changes require:

- Design Review
- Human Approval

This document is the primary gameplay specification.

---

# END OF DOCUMENT