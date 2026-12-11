# Experiment 4 – JIRA Issues and JIRA Issue Types

## Aim
To understand what an issue is in JIRA, the different issue types, and how to create them.

## What is a JIRA Issue?
- An **issue** is any single piece of work that must be tracked: a bug, a task, a new feature, a request.
- Every issue has a **key** like `LIB-12` (project key + number), a **summary**, a **status**, an **assignee** and more.
- Issues move through a **workflow** (e.g., To Do → In Progress → Done).

## Default Issue Types (Jira Software)
| Issue type | Use | Example (Library system) |
|---|---|---|
| **Epic** | A big piece of work, split into many stories | "Book Issue and Return module" |
| **Story** | A feature from the user's point of view: "As a ___, I want ___ so that ___" | "As a librarian, I want to issue a book to a member so that I can record loans" |
| **Task** | A normal work item, not a user feature | "Set up database tables" |
| **Bug** | A fault or error in the software | "Fine is calculated wrongly for 2-day late return" |
| **Sub-task** | A small part of a Story/Task/Bug. Cannot exist alone | "Write test cases for Issue Book" |

### Hierarchy (big to small)
```
Epic
 └── Story / Task / Bug
        └── Sub-task
```

### Other types you may see
- **Improvement / New Feature** (older Jira versions)
- **Incident, Problem, Change, Service Request** (Jira Service Management)
- **Custom issue types** – you can make your own, e.g. "Defect", "Change Request".

## Practical steps (take a screenshot at each step)
**A. Create an issue**
1. Open your `Library System` project.
2. Click **Create** (top bar).
3. Choose **Project** = Library System.
4. Choose **Issue type** = Story.
5. **Summary:** `Issue a book to a member`.
6. **Description:** write the user story + acceptance points.
7. Set **Priority**, **Assignee**, **Labels**, then **Create**.
8. Repeat to create at least: 1 Epic, 2 Stories, 1 Task, 1 Bug, 1 Sub-task.

**B. Create a Sub-task**
1. Open a Story → click **Add a child issue** (or **Create sub-task**).
2. Summary: `Write unit tests for issue book`. Create.

**C. Link issues**
1. Open the Bug → **Link issue** → choose "relates to" / "blocks" → pick another issue.

**D. Move an issue through the workflow**
1. Open an issue → click the status button (To Do) → change to In Progress → Done. Screenshot each state.

**E. Add a custom issue type (needs admin / Company-managed project)**
1. Settings (gear) → **Issues** → **Issue types** → **Add issue type**.
2. Name: `Change Request`, type: Standard issue type → Add.
3. Go to **Issue type schemes** → edit the scheme of your project → drag `Change Request` into "Issue types for current scheme" → Save.

## Table for your record (fill with your own screenshot data)
| Key | Type | Summary | Status | Assignee |
|---|---|---|---|---|
| LIB-1 | Epic | Book Issue and Return module | To Do | |
| LIB-2 | Story | Issue a book to a member | In Progress | |
| LIB-3 | Task | Create database tables | Done | |
| LIB-4 | Bug | Wrong fine calculation | To Do | |
| LIB-5 | Sub-task | Write unit tests | To Do | |

## Result
Different issue types were studied and created in JIRA.

## Viva questions
- What is an issue? What is an issue key?
- Story vs Task vs Bug?
- Can a sub-task exist without a parent? (No.)
- Epic vs Story? (Epic is large, contains many stories.)
- What are issue links? (Show relation: blocks, is blocked by, duplicates, relates to.)
