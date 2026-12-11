# Experiment 5 – Activity Diagrams
**(a) Library Information System (b) ATM System**

## Aim
To draw activity diagrams for the library system and the ATM system using StarUML.

## Theory
- **Activity diagram** = a flowchart for a process. It shows the STEPS and DECISIONS, step by step, from start to end.
- Elements:
  | Symbol | Name | Meaning |
  |---|---|---|
  | Filled black circle | **Initial node** | Start |
  | Rounded rectangle | **Action** | One step ("Validate PIN") |
  | Diamond | **Decision** | Yes/No branch with guards like `[PIN correct]` |
  | Diamond (merge) | **Merge** | Brings branches back together |
  | Thick bar | **Fork / Join** | Split into parallel paths / wait for all of them |
  | Circle with a dot inside | **Activity final** | End of the whole activity |
  | Arrow | **Control flow** | Direction of flow |
  | Vertical/horizontal lanes | **Swimlane (Partition)** | Who does which step |
- Use it to show the flow of a use case or a business process.

## Steps in StarUML
1. Right-click `Untitled Model` → **Add Diagram → Activity Diagram**.
2. **Swimlanes (optional but recommended):** Toolbox → **Swimlane (Vertical)** or **Partition**. Draw one per actor (Member, Librarian, System). Name each in its header.
3. Toolbox → **Initial** → click inside the first lane.
4. Toolbox → **Action** → click in the lane of whoever does it. Double-click → type name (e.g. `Validate member`).
5. Toolbox → **Decision** for each yes/no question. Name it as a question if you want.
6. Toolbox → **Control Flow** → click the source, then the target. Double-click the arrow and write the **guard** in brackets: `[Yes]`, `[No]`, `[PIN correct]`.
7. Every Decision must have **at least 2 outgoing arrows**, each with a guard.
8. Use **Merge** (another Decision node) where branches join again.
9. Toolbox → **Activity Final** at the end. A diagram can have more than one end.
10. Save and Export as PNG.

---
## 5(a) Library Information System (Issue → Return book)

![Library activity](5a_library_activity.png)

**Swimlanes:** Member | Librarian | System

**Order of nodes to add:**
1. Initial node
2. (Member) Search for a book → Request book at counter
3. (Librarian) Enter member ID and book ID
4. (System) Validate member → **Decision: Member valid?**
   - [No] → Show "Invalid member" → End
   - [Yes] → Check book availability → **Decision: Book available?**
     - [No] → Offer to reserve → End
     - [Yes] → Create loan record (set due date) → Mark book "Issued"
5. (Librarian) Hand over book and receipt
6. (Member) Read book → Return book on/before due date
7. (Librarian) Scan returned book
8. (System) **Decision: Returned after due date?**
   - [Yes] → Calculate fine → (Member) Pay fine → merge
   - [No] → merge
9. (System) Mark book "Available" → Close loan record
10. Activity Final

---
## 5(b) ATM System (Withdraw cash)

![ATM activity](5b_atm_activity.png)

**Swimlanes:** Customer | ATM / Bank System

**Order of nodes to add:**
1. Initial node
2. (Customer) Insert card
3. (ATM) Read card, ask for PIN
4. (Customer) Enter PIN
5. (ATM) Validate PIN → **Decision: PIN correct?**
   - [Yes] → Show menu → (Customer) Select "Withdraw cash", enter amount → **Decision: Balance sufficient?**
     - [No] → Show "Insufficient balance"
     - [Yes] → **Decision: Cash available in ATM?**
       - [No] → Show "ATM out of cash"
       - [Yes] → Dispense cash → Update account balance → Print receipt
   - [No] → **Decision: 3 wrong attempts?**
     - [Yes] → Retain card and block
     - [No] → Show "Wrong PIN, try again" (flow can loop back to "Enter PIN")
6. All branches merge → Eject card → (Customer) Take card, cash and receipt
7. Activity Final

> Tip: To show the retry loop, draw a flow from "Show wrong PIN" back to "Enter PIN". The PNG here simplifies it by going to the end.

## Result
Activity diagrams for the library and ATM systems were drawn.

## Viva questions
- Activity diagram vs flowchart? (Activity diagram supports parallel flows with fork/join and swimlanes.)
- What is a swimlane?
- Decision vs merge?
- Fork vs join?
- Activity final vs flow final? (Activity final ends everything. Flow final ends only one path.)

## Common mistakes
- Decision arrows without guards.
- Putting objects/classes in an activity diagram.
- More than one initial node.
- Dead ends (an action with no outgoing arrow).
