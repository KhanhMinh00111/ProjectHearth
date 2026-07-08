# ECONOMY SYSTEM

Document ID: SYS-014

Version: 1.0.0

Status: Production Specification

Owner: Gameplay Engineering

Last Updated: YYYY-MM-DD


---

# PURPOSE

The Economy System manages all economic gameplay in Project Hearth.

The system controls:

- Player currency.
- Item valuation.
- Transactions.
- Basic progression checks.

The Economy System provides economic rules but does not control UI, shops, or vendors.


---

# DESIGN PHILOSOPHY

Economy is data-driven.

Items define their value.

Economy validates transactions.

Other systems request economic operations.

The Economy System never directly modifies inventory.


---

# ARCHITECTURE

```
ItemDefinition

      |

      v

EconomySystem

      |

      v

Transaction Result

      |

      v

InventorySystem
```


---

# RESPONSIBILITIES

The Economy System is responsible for:

- Managing player currency.
- Calculating item value.
- Processing transactions.
- Validating purchases.
- Publishing economy events.


---

# NON-RESPONSIBILITIES

The Economy System does not:

- Display shop UI.
- Manage vendor NPCs.
- Store inventory.
- Spawn items.
- Handle dialogue.
- Control progression content.


---

# CURRENCY SYSTEM


Version 1.0 supports one currency:


Gold


Example:

```
Player Gold: 1250
```


Future versions may support:

- Multiple currencies.
- Reputation.
- Special tokens.


---

# PLAYER MONEY MODEL


Player economy state:


PlayerCurrencyRuntime


Contains:


Current Gold


Maximum Gold:

Unlimited in Version 1.0



---

# ITEM VALUE


Item value comes from ItemDefinition.


Required fields:


Buy Price


Sell Price


Example:


ITEM_TURNIP


Buy Price:

20


Sell Price:

35



---

# TRANSACTION MODEL


Every transaction produces:


TransactionResult


Contains:


Success


Transaction Type


Item ID


Quantity


Gold Change



---

# SELL FLOW


Player sells item:


InventorySystem

↓

EconomySystem.ValidateSell()

↓

Calculate Value

↓

Remove Item

↓

Add Gold

↓

Publish Event



---

# BUY FLOW


Version 1.0 supports internal purchase logic only.


Flow:


EconomySystem

↓

Validate Gold

↓

Remove Gold

↓

Inventory Add Item



Shop UI is not implemented.


---

# PUBLIC API


## Get Money


```
GetGold()
```


Returns current player currency.



---


## Add Money


```
AddGold(
Amount
)
```


Adds currency.



---


## Remove Money


```
RemoveGold(
Amount
)
```


Removes currency if possible.



---


## Sell Item


```
SellItem(
ItemID,
Quantity
)
```


Returns TransactionResult.



---


## Calculate Value


```
CalculateSellValue(
ItemID,
Quantity
)
```


Returns total value.



---


# EVENTS


The Economy System publishes:


## OnGoldChanged


Payload:


Old Amount

New Amount



---


## OnItemSold


Payload:


Item ID

Quantity

Gold Earned



---


## OnPurchaseCompleted


Payload:


Item ID

Quantity

Gold Spent



---

# PROGRESSION SUPPORT


Economy provides basic progression queries.


Example:


```
HasEnoughGold(
Amount
)
```


Future progression systems may use:

- Player Level
- Experience
- Unlock Conditions


---

# SAVE DATA


EconomySaveData contains:


Current Gold


Transaction History:

Not stored in Version 1.0



---

# PERFORMANCE


Requirements:


- Transaction processing should be instant.
- No frame-based updates.
- No continuous calculations.



---

# ERROR HANDLING


Reject:


Negative transactions


Selling unavailable items


Buying without enough money


Invalid Item IDs


Invalid quantities



Economy state must never become negative.



---

# FUTURE EXTENSIONS


Not included in Version 1.0:


- Shop System
- NPC Vendors
- Dynamic Pricing
- Supply/Demand
- Contracts
- Trading
- Market Events
- Investments


---

# IMPLEMENTATION CHECKLIST


## Data Layer

□ Add item price data

□ Create TransactionResult

□ Create EconomySaveData



---

## Gameplay Layer

□ Implement EconomySystem

□ Implement Currency Runtime

□ Implement Sell Item

□ Implement Add/Remove Gold



---

## Integration


□ Connect InventorySystem

□ Connect ItemSystem

□ Connect SaveSystem



---

## Testing


□ Sell crop successfully

□ Correct gold received

□ Cannot sell unavailable item

□ Cannot create negative gold

□ Save/Load preserves money



---

# ACCEPTANCE CRITERIA


Economy System is complete when:


- Player owns currency.
- Items have economic values.
- Crops can be sold.
- Money updates correctly.
- Transactions are validated.
- Economy state survives save/load.
- No shop dependency exists.



---

# CHANGE POLICY


Changes require:

Gameplay Review

Human Approval


---

# END OF DOCUMENT