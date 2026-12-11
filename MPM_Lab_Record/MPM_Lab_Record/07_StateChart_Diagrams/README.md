# Experiment 7 – State Chart Diagrams
**(a) Library Information System (b) ATM System**

## Aim
To draw state chart (state machine) diagrams for the library and ATM systems using StarUML.

## Theory
- A **state chart diagram** shows the **different states ONE object goes through in its life**, and what **events** move it from one state to another.
- Pick ONE object. (Library → `Book`. ATM → `ATM`.) Do not mix objects.
- Elements:
  | Element | Meaning |
  |---|---|
  | Initial state (black dot) | Where the object starts |
  | State (rounded box) | A condition the object stays in for some time ("Issued") |
  | Transition (arrow) | Move from one state to another |
  | Final state (bullseye) | End of the object's life |
  | Choice / Decision | Branch based on a condition |
  | Composite state | A state containing sub-states |
- **Transition label format:** `event [guard] / action`
  - **event** = what happens (`issue(member)`)
  - **[guard]** = condition that must be true (`[renewals < 2]`)
  - **/ action** = what the object does (`/ payFine()`)

## Steps in StarUML
1. Right-click `Untitled Model` → **Add Diagram → Statechart Diagram**.
2. Toolbox → **Initial** → click on page.
3. Toolbox → **State** → click on page for each state. Double-click → name it (`Available`, `Issued`…).
4. Toolbox → **Final** for the end state.
5. Toolbox → **Transition**. Click the source state, then the target state.
6. Double-click the transition → type the label, e.g. `issue(member)` or `[PIN wrong AND attempts < 3] / showError()`.
   - Or select the transition → Properties panel → fill **Trigger/Event**, **Guard**, **Effect**.
7. **Self-transition** (e.g., Renew): click the Transition tool, click the state, then click the same state again.
8. Save and Export as PNG.

---
## 7(a) Library Information System – states of a **Book**

![Library state chart](7a_library_statechart.png)

**States to add:** Available, Reserved, Issued, Overdue, Lost, Under Repair  (+ Initial and Final)

| From | Event / [guard] / action | To |
|---|---|---|
| Initial | book added to catalogue | Available |
| Available | `issue(member)` | Issued |
| Available | `reserve(member)` | Reserved |
| Reserved | `issue(member)` | Issued |
| Reserved | reservation expired / cancelled | Available |
| Issued | `renew()` [renewals < 2] | Issued (self) |
| Issued | [today > dueDate] | Overdue |
| Issued | `return()` [no reservation] | Available |
| Issued | `return()` [reservation exists] | Reserved |
| Overdue | `return()` / `payFine()` | Available |
| Issued / Overdue | `reportLost()` | Lost |
| Available | `sendForRepair()` | Under Repair |
| Under Repair | `repairDone()` | Available |
| Lost | removed from catalogue | Final |

---
## 7(b) ATM System – states of the **ATM**

![ATM state chart](7b_atm_statechart.png)

**States to add:** Idle, Card Inserted, PIN Entry, Authenticated, Processing, Dispensing, Ejecting Card, Card Retained, Out of Service

| From | Event / [guard] / action | To |
|---|---|---|
| Initial | power on | Idle |
| Idle | `insertCard()` | Card Inserted |
| Card Inserted | card read OK / `askPIN()` | PIN Entry |
| Card Inserted | card unreadable / `ejectCard()` | Idle |
| PIN Entry | [PIN correct] | Authenticated |
| PIN Entry | [PIN wrong AND attempts < 3] / `showError()` | PIN Entry (self) |
| PIN Entry | [PIN wrong AND attempts = 3] | Card Retained |
| Authenticated | `selectTransaction()` | Processing |
| Processing | [withdraw AND balance OK] | Dispensing |
| Processing | [failed] / `showMessage()` or [done] | Authenticated |
| Dispensing | cash taken / `printReceipt()` | Authenticated |
| Authenticated | exit or timeout | Ejecting Card |
| Ejecting Card | card taken | Idle |
| Card Retained | bank unblocks | Idle |
| Idle | fault or no cash | Out of Service |
| Out of Service | maintenance done | Idle |

## Result
State chart diagrams for the library Book and the ATM were drawn.

## Viva questions
- What is a state? An event? A guard? A transition?
- State chart vs activity diagram? (State chart = life of ONE object by events. Activity = flow of a process by steps.)
- What is a self-transition?
- Can an object have more than one initial state? (No, only one.)
- What is a composite state?

## Common mistakes
- Using actions ("Validate PIN") as states. States are conditions ("PIN Entry"), not actions.
- Drawing the whole system instead of one object.
- No guards on branching transitions.
