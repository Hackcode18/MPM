# Experiment 9 – Class Diagrams
**(a) Library Information System (b) ATM System**

## Aim
To design class diagrams for the library and ATM systems using StarUML.

## Theory
- **Class diagram** shows the **structure** of a system: the classes, their data (attributes), their actions (operations) and how classes are related. It is the main diagram of object-oriented design.
- A class box has 3 parts:
  ```
  ┌─────────────┐
  │  ClassName  │
  ├─────────────┤
  │ - attribute │   (data)
  ├─────────────┤
  │ + operation()│  (behaviour)
  └─────────────┘
  ```
- **Visibility:** `+` public, `-` private, `#` protected.
- **Relationships:**
  | Relationship | Symbol | Meaning | Example |
  |---|---|---|---|
  | **Association** | plain line | Classes are connected | Member – Loan |
  | **Aggregation** | hollow diamond | "has-a", parts can live alone | Library ◇— Book |
  | **Composition** | filled diamond | "owns", parts die with whole | ATM ◆— CashDispenser |
  | **Generalization (inheritance)** | hollow triangle | "is-a" | Student ▷ Member |
  | **Dependency** | dashed arrow | One class uses another | |
  | **Multiplicity** | `1`, `0..1`, `*`, `1..*` | How many objects | 1 Member – * Loan |
- **Abstract class:** name in italics; cannot be created directly (Member, Account, Transaction).

## Steps in StarUML
1. Right-click `Untitled Model` → **Add Diagram → Class Diagram**.
2. Toolbox → **Class** → click on page. Double-click the name and type it (e.g., `Book`).
3. **Add attributes:** right-click the class → **Add → Attribute**. Type like `title : String`. Press Enter. For visibility, select the attribute → Properties → **Visibility** = private. (Or just type `- title : String` in the compartment.)
4. **Add operations:** right-click the class → **Add → Operation**. Type `checkAvailability() : boolean`.
5. **Association:** Toolbox → **Association** → click class A, then class B. Double-click the line to name it ("borrows").
6. **Multiplicity:** select the association → Properties → expand **End1** and **End2** → set **Multiplicity** (`1`, `*`, `0..1`).
7. **Aggregation/Composition:** Toolbox → **Aggregation** or **Composition**. Click the PART first, then the WHOLE (the diamond appears at the whole end). If the diamond is on the wrong side, check the *aggregation* property of the ends in Properties.
8. **Inheritance:** Toolbox → **Generalization**. Click the CHILD first, then the PARENT (arrow head at the parent).
9. **Abstract class:** select class → Properties → tick **isAbstract**.
10. Save and Export as PNG.

---
## 9(a) Library Information System

![Library class diagram](9a_library_class.png)

| Class | Attributes | Operations |
|---|---|---|
| **Library** | name, address | addBook(), removeBook(), registerMember() |
| **Book** | bookId, title, author, isbn, status | checkAvailability(), updateStatus() |
| **Member** (abstract) | memberId, name, email, phone | search(), reserveBook() |
| **Student** (child of Member) | rollNo, maxBooks = 3 | – |
| **Faculty** (child of Member) | department, maxBooks = 10 | – |
| **Librarian** | staffId, name | issueBook(), returnBook(), collectFine() |
| **Loan** | loanId, issueDate, dueDate, returnDate | renew(), calculateFine() |
| **Reservation** | reservationId, reservedOn | cancel() |
| **Fine** | fineId, amount, paid | pay() |

**Relationships:**
- Library 1 ◇— * Book, Member, Librarian (aggregation)
- Member ◁— Student, Faculty (inheritance)
- Member 1 — * Loan (borrows); Book 1 — * Loan
- Member 1 — * Reservation; Book 1 — * Reservation
- Loan 1 ◆— 0..1 Fine (composition: fine belongs to a loan)
- Librarian 1 — * Loan (processes)

---
## 9(b) ATM System

![ATM class diagram](9b_atm_class.png)

| Class | Attributes | Operations |
|---|---|---|
| **Bank** | bankName, branchCode | verifyPIN(), getAccount() |
| **Customer** | customerId, name, address, phone | – |
| **Card** | cardNumber, expiryDate, pinHash, blocked | isValid() |
| **Account** (abstract) | accountNo, balance | getBalance(), debit(), credit() |
| **SavingsAccount** | interestRate | – |
| **CurrentAccount** | overdraftLimit | – |
| **ATM** | atmId, location, cashAvailable | readCard(), authenticate(), startTransaction(), ejectCard() |
| **Transaction** (abstract) | transactionId, date, amount | execute() |
| **Withdrawal / Deposit / BalanceInquiry** | – | (inherit execute()) |
| **CashDispenser** | – | dispense() |
| **Keypad** | – | readInput() |
| **Screen** | – | display() |
| **ReceiptPrinter** | – | print() |

**Relationships:**
- Customer 1 — 1..* Card, and 1 — 1..* Account
- Card * — 1 Bank; Account * — 1 Bank; ATM * — 1 Bank
- Account ◁— SavingsAccount, CurrentAccount
- Transaction ◁— Withdrawal, Deposit, BalanceInquiry
- ATM 1 ◆— 1 CashDispenser, Keypad, Screen, ReceiptPrinter (composition: parts of the ATM)
- ATM 1 — * Transaction (performs); Transaction * — 1 Account (acts on)

## Result
Class diagrams for the library and ATM systems were designed.

## Viva questions
- Aggregation vs composition? (Aggregation: part can exist alone. Composition: part dies with whole.)
- What is multiplicity?
- What is an abstract class?
- Association vs dependency?
- How do you read `Member 1 — * Loan`? (One member can have many loans; each loan belongs to one member.)
- What do `+`, `-`, `#` mean?

## Common mistakes
- Putting the diamond at the wrong end.
- Missing multiplicity.
- Making every class a child of one big class.
- Attributes that are really other classes (e.g., `loan : Loan` inside Member). Use an association line instead.
