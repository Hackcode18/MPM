# Experiment 6 – JIRA Components and Issue Attributes

## Aim
To study JIRA components and the different attributes (fields) of a JIRA issue.

## JIRA Components
- A **component** is a **sub-section of a project**. It groups issues by part of the product.
- Examples for Library System: `Member Module`, `Book Module`, `Fine Module`, `Reports`, `Database`.
- Each component can have a **Component Lead** (person) and a **Default Assignee**.

### Why use components?
- Group related issues together.
- Auto-assign issues to the right person (e.g., Fine Module → Ravi).
- Filter and report per module (e.g., "show all bugs in Fine Module").
- Show who owns which part of the product.

### Components vs Labels vs Versions
| | Component | Label | Version |
|---|---|---|---|
| Purpose | Part of product | Free tag for search | Release of product |
| Set by | Project admin | Any user | Project admin |
| Example | Fine Module | urgent, ui | 1.0, 2.0 |

### Steps to create components
1. Open your project → left menu → **Project settings** → **Components**.
   (In some versions: Project → Components tab.)
2. Click **Create component**.
3. Name: `Fine Module`, Description: "Handles fine calculation", **Component lead:** choose a user, **Default assignee:** *Component lead*. Save.
4. Create 3–4 components (Member Module, Book Module, Fine Module, Reports).
5. Create an issue → in the **Components** field pick `Fine Module` → note that Assignee is filled automatically.
6. Screenshot the components list and an issue showing the component.

## JIRA Issue Attributes (Fields)
| Attribute | Meaning |
|---|---|
| **Project** | Which project the issue belongs to |
| **Issue Type** | Bug / Story / Task / Epic / Sub-task |
| **Summary** | One-line title (required) |
| **Description** | Detailed explanation, steps to reproduce |
| **Priority** | Highest, High, Medium, Low, Lowest |
| **Status** | Current workflow step (To Do, In Progress, Done) |
| **Resolution** | Why it was closed: Done, Won't Do, Duplicate, Cannot Reproduce |
| **Reporter** | Person who created the issue |
| **Assignee** | Person responsible for it |
| **Labels** | Free-text tags |
| **Components** | Part of project affected |
| **Affects Version/s** | Release in which bug was found |
| **Fix Version/s** | Release in which it will be fixed |
| **Environment** | OS, browser, hardware (mostly for bugs) |
| **Due Date** | Deadline |
| **Original Estimate / Time Tracking** | Planned time, time spent, time remaining |
| **Story Points** | Size of work in Scrum |
| **Sprint** | Which sprint it belongs to |
| **Epic Link / Parent** | The Epic or parent issue |
| **Attachments** | Files, screenshots |
| **Linked Issues** | Blocks, duplicates, relates to |
| **Comments / Work log / History** | Discussion and audit trail |
| **Created / Updated / Resolved** | Automatic dates |

### Types of fields
- **System fields:** built in (Summary, Status, Reporter).
- **Custom fields:** added by admin (e.g., "Customer Name", "Test Environment").
- **Required vs optional:** controlled by **Field Configuration Scheme** (see Experiment 2).

### Steps to see and add attributes
1. Open any issue and screenshot the details panel (right side) showing the fields.
2. **Add a custom field (admin):** Settings → **Issues** → **Custom fields** → **Create custom field** → pick type (Text, Number, Select list, Date…) → name it `Module Owner` → Create.
3. Choose which **screens** to show it on (Default screen) → Update.
4. Create a new issue → verify the new field appears.
5. **Make a field required:** Settings → Issues → **Field configurations** → open the config → find the field → **Required**.

## Result
JIRA components and issue attributes were studied and created in JIRA.

## Viva questions
- What is a component? Give one example.
- Component vs label?
- Affects Version vs Fix Version?
- Reporter vs Assignee?
- What are custom fields?
- Priority vs Severity? (Priority = how soon to fix. Severity = how bad the problem is.)
