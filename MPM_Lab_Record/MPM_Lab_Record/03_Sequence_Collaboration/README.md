# Experiment 3 – Sequence and Collaboration Diagrams
**(a) Library Information System (b) Use case: Student registers for a course**

## Aim
To draw sequence and collaboration (communication) diagrams in StarUML.

## Theory
- Both are **interaction diagrams**: they show how objects talk to each other by sending messages to finish one use case.
- **Sequence diagram:** focuses on **time order**. Time flows top to bottom.
  - **Lifeline** = object box with a dashed line going down.
  - **Activation bar** = thin rectangle showing the object is busy.
  - **Message** = arrow with a method name. Solid arrow = call. Dashed arrow = return.
  - **Combined fragment (alt)** = if/else box.
- **Collaboration diagram** (called **Communication diagram** in UML 2 and StarUML): focuses on **which objects are linked**. Messages have **numbers** (1, 2, 3…) to show order.
- Both show the SAME information. Only the view is different. If you can draw one, you can convert it to the other.

## Steps in StarUML – Sequence diagram
1. Right-click `Untitled Model` → **Add Diagram → Sequence Diagram**.
2. Toolbox → **Lifeline**. Click on the page for each object. Name format: `:IssueBookUI` (colon then class name). For the user, use an **Actor** lifeline: Toolbox → **Actor** (or Lifeline then set its type to an actor).
3. Place the lifelines left → right in the order messages are used: Actor, UI, Controller, then entity objects.
4. Toolbox → **Message** (synchronous). Click on the source lifeline's dashed line, then drag to the target lifeline's dashed line. Double-click the arrow and type the method name, e.g. `issueBook(memberId, bookId)`.
5. Toolbox → **Reply Message** (dashed). Use it for return values.
6. For if/else: Toolbox → **Combined Fragment**. Draw it around the messages. Select it → in Properties set **interactionOperator = alt**. Add a second **operand** (right-click → Add Operand) and write the conditions in `guard`, e.g. `[book available]` and `[else]`.
7. Messages must be placed top to bottom in time order. Drag an arrow up/down to change its position.
8. Save, and Export as PNG.

## Steps in StarUML – Collaboration (Communication) diagram
1. In the Model Explorer, find your **Interaction** (it was created with the sequence diagram). Right-click it → **Add Diagram → Communication Diagram**.
2. Drag the same lifelines from Model Explorer into the new diagram (or create new ones with the **Lifeline** tool).
3. Join the objects: Toolbox → **Connector**. Click one object, then the other.
4. Add messages: Toolbox → **Message**, then click on a connector. A message with an arrow appears on the link.
5. Type the number and name as the label: `1: enterMemberId()`, `2: issueBook()`, … Use numbers so that order is clear.
6. For conditions, put the guard before the name: `5: [available] create()`.
7. Save and Export as PNG.

> If your StarUML version does not show the Communication Diagram option, use **Add Diagram → Communication Diagram** directly under the model, then use the **Lifeline**, **Connector** and **Message** tools in the toolbox.

---
## 3(a) Library Information System – Use case: Issue Book

**Objects:** Librarian (actor), `:IssueBookUI`, `:LibraryController`, `:Member`, `:Book`, `:Loan`

### Sequence diagram
![Library sequence](3a_library_sequence.png)

**Messages to add, in order:**
1. Librarian → IssueBookUI : `enterMemberId, enterBookId`
2. IssueBookUI → LibraryController : `issueBook(memberId, bookId)`
3. LibraryController → Member : `verifyMember(memberId)` (reply: memberValid)
4. LibraryController → Book : `checkAvailability(bookId)` (reply: status)
5. **alt [book available]:**
   - LibraryController → Loan : `create(memberId, bookId, dueDate)`
   - LibraryController → Book : `updateStatus("Issued")`
   - LibraryController → IssueBookUI : `issueSuccess(dueDate)`
   - IssueBookUI → Librarian : show receipt
6. **else [not available]:** LibraryController → IssueBookUI : `issueFailed("Not available")`

### Collaboration diagram
![Library collaboration](3a_library_collaboration.png)

Links: Librarian–UI, UI–Controller, Controller–Member, Controller–Book, Controller–Loan.
Messages numbered 1 to 7 as in the diagram.

---
## 3(b) Use case: Student Registers for a Course

**Objects:** Student (actor), `:RegistrationUI`, `:RegistrationController`, `:Student`, `:Course`, `:Enrollment`

### Sequence diagram
![Registration sequence](3b_course_registration_sequence.png)

**Messages to add, in order:**
1. Student → RegistrationUI : `selectCourse(courseId)`
2. RegistrationUI → RegistrationController : `registerCourse(studentId, courseId)`
3. RegistrationController → Student : `getCompletedCourses()`
4. RegistrationController → Course : `checkPrerequisites(completedList)`
5. RegistrationController → Course : `checkSeatAvailability()`
6. **alt [prerequisites met AND seats available]:**
   - RegistrationController → Enrollment : `create(studentId, courseId)`
   - RegistrationController → Course : `reduceSeats()`
   - RegistrationController → RegistrationUI : `registrationSuccess`
   - UI → Student : show confirmation
7. **else:** RegistrationController → RegistrationUI : `registrationFailed(reason)`

### Collaboration diagram
![Registration collaboration](3b_course_registration_collaboration.png)

## Result
Sequence and collaboration diagrams were drawn for the library system and for student course registration.

## Viva questions
- Sequence vs collaboration diagram? (Same info; sequence shows time order, collaboration shows object links and uses numbers.)
- What is a lifeline? An activation bar?
- What does a dashed arrow mean? (Return message.)
- Why do we use a Controller object? (It separates screen from business logic, so UI doesn't talk directly to data objects.)
- What is the `alt` fragment? (If/else.) What is `opt`? (Only if, no else.) What is `loop`? (Repeat.)

## Common mistakes
- Messages in the wrong order.
- Method names that are not verbs (use `checkAvailability()`, not `availability`).
- Forgetting the return arrows or the alt box for success/failure.
- Collaboration diagram without numbers.
