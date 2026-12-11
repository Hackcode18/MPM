# Experiment 1 – Use Case Diagrams
**(a) Library Information System (b) Banking System**

## Aim
To draw use case diagrams for a library system and a banking system using StarUML.

## Software
StarUML (any version 4/5/6).

## Theory (write this in your record)
- **Use case diagram** shows WHAT a system does, and WHO uses it. It does not show how.
- **Actor** = a person or outside system that uses the system (stick figure).
- **Use case** = one task the system does for an actor (oval).
- **System boundary** = rectangle around all use cases. Actors stay outside it.
- **Association** = plain line between actor and use case.
- **Include** (`<<include>>`) = the base use case ALWAYS calls the other one. Arrow goes from base → included. Example: Issue Book includes Login.
- **Extend** (`<<extend>>`) = optional extra behaviour that happens only on a condition. Arrow goes from the extra → base. Example: Calculate Fine extends Return Book (only if late).
- **Generalization** = one actor/use case is a special type of another (hollow triangle arrow).

## Steps in StarUML (do this for each diagram)
1. File → New → Empty Project.
2. Right-click `Untitled Model` → **Add Diagram → Use Case Diagram**.
3. Rename the diagram (e.g., `Library Use Case`) in the Model Explorer.
4. **System boundary:** Toolbox → **Subject** (rectangle). Click and drag a big rectangle. Double-click its title and type `Library Information System`.
5. **Actors:** Toolbox → **Actor**. Click on the page OUTSIDE the rectangle (members on left, staff on right). Double-click and name each actor.
6. **Use cases:** Toolbox → **UseCase**. Click INSIDE the rectangle. Double-click and type each name. (Use "verb + noun": Issue Book, Return Book.)
7. **Connect actor to use case:** Toolbox → **Association**. Click the actor, then click the use case.
8. **Include:** Toolbox → **Include**. Click the BASE use case first, then the INCLUDED one. (Label `«include»` appears automatically.)
9. **Extend:** Toolbox → **Extend**. Click the EXTRA use case first, then the BASE one.
10. Select all → drag to tidy so lines don't cross much.
11. Save (Ctrl+S) and Export: File → Export Diagram As → PNG.

## 1(a) Library Information System

![Library use case](1a_library_usecase.png)

**Actors:** Member (student/faculty), Librarian, Admin

| Actor | Use cases |
|---|---|
| Member | Search Book, Reserve Book, Renew Book, Pay Fine |
| Librarian | Issue Book, Return Book, Manage Books, Manage Members |
| Admin | Generate Reports, Manage Members |

**Relationships to add (this is where marks are):**
- Issue Book **includes** Login and Check Availability
- Reserve Book **includes** Login
- Renew Book **includes** Login
- Calculate Fine **extends** Return Book (only when book is late)
- Pay Fine **extends** Calculate Fine (only when a fine exists)

## 1(b) Banking System

![Banking use case](1b_banking_usecase.png)

**Actors:** Customer, Bank Teller, Bank Manager

| Actor | Use cases |
|---|---|
| Customer | Open Account, Deposit, Withdraw, Transfer Funds, Check Balance, Print Statement, Apply for Loan |
| Bank Teller | Open Account, Close Account, Deposit |
| Bank Manager | Approve Loan |

**Relationships to add:**
- Deposit, Withdraw, Transfer, Check Balance **include** Authenticate
- Withdraw and Transfer **include** Check Sufficient Balance
- Open Account **includes** Verify Customer Documents
- Approve Loan **extends** Apply for Loan (only when loan is requested)

## Result
Use case diagrams for the library and banking systems were drawn using StarUML.

## Viva questions
- Difference between include and extend? (Include = always happens. Extend = only sometimes, on a condition.)
- Which way does the extend arrow point? (From the extra use case to the base use case.)
- Why are actors outside the box? (They are outside the system.)
- Can an actor be another system? (Yes, e.g., a payment gateway.)

## Common mistakes
- Putting actors inside the system boundary.
- Drawing include/extend arrows in the wrong direction.
- Writing steps/flow inside use cases (that belongs to activity diagram).
