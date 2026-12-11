# Experiment 8 – Introduction to TFS (Team Foundation Server)

## Aim
To understand what TFS is, its parts, and why it is used.

## What is TFS?
- **Team Foundation Server (TFS)** is a Microsoft product for **managing the whole software project**: code storage, work tracking, build, test and release, all in one place.
- It was first released in 2005. From 2019 it is called **Azure DevOps Server** (self-hosted). The cloud version is **Azure DevOps Services** (earlier "Visual Studio Team Services – VSTS").
- Works with **Visual Studio**, Eclipse and the web browser.

## Main Features / Parts of TFS
| Part | What it does |
|---|---|
| **Source control** | Stores code and keeps history. Two types: **TFVC** (centralized, Team Foundation Version Control) and **Git** (distributed) |
| **Work item tracking** | Track Bugs, Tasks, User Stories, Epics, Features (like JIRA issues) |
| **Build automation (Build)** | Automatically compile code and run tests when code is checked in (Continuous Integration) |
| **Release management** | Automatically deploy the build to Dev, Test, Production |
| **Test management (Test Plans)** | Create test plans, test cases, run tests and log bugs |
| **Reporting / Dashboards** | Charts: burndown, velocity, bug trends |
| **Team Rooms / Wiki** | Team communication and documents |
| **Project portal (SharePoint)** | Shared documents (older versions) |

## TFS Architecture (simple)
```
 Clients: Visual Studio / Web browser / Eclipse
                |
         Application Tier (IIS web service)
                |
   Data Tier (SQL Server – stores code, work items, builds)
                |
        Build Agents (machines that compile and test)
```
- **Team Project Collection:** a group of team projects.
- **Team Project:** one project (e.g., Library System) with its own code, work items, builds.

## Process Templates in TFS
A process template defines work item types and workflow for the project:
- **Agile** – User Stories, Tasks, Bugs
- **Scrum** – Product Backlog Items, Tasks, Bugs, Impediments
- **CMMI** – Requirements, Change Requests, Risks, Reviews (formal process)

## Advantages
- One tool for the full life cycle.
- Good link between code, work items and builds (you can see which check-in fixed which bug).
- Strong integration with Visual Studio and Microsoft stack.
- Role-based security.
- Can be installed on the company's own server (good for privacy).

## Disadvantages
- Mostly Windows / Microsoft-based.
- Needs a server and SQL Server for the on-premise version.
- Costly licences for big teams.

## TFS vs JIRA vs Git (quick comparison)
| | TFS / Azure DevOps | JIRA | Git (GitHub) |
|---|---|---|---|
| Main job | Full ALM (code + tracking + build + release) | Issue and project tracking | Version control only |
| Code storage | Yes (TFVC/Git) | No (needs Bitbucket/GitHub) | Yes |
| Build/release | Yes | No (needs Jenkins etc.) | Limited (Actions) |

## Practical (screenshots to include)
1. Sign up at https://dev.azure.com (free, up to 5 users) – this is the current online version of TFS.
2. Click **New project** → name `LibrarySystem` → Visibility: Private → Version control: Git → Work item process: Agile → Create.
3. Screenshot the left menu: **Overview, Boards, Repos, Pipelines, Test Plans, Artifacts**. Write one line for each:
   - Boards = work items, sprints, backlogs
   - Repos = source code
   - Pipelines = build and release
   - Test Plans = testing
   - Artifacts = packages (NuGet, npm)

## Result
TFS and its components were studied.

## Viva questions
- What is TFS? What is it called now? (Azure DevOps Server.)
- TFVC vs Git? (TFVC = central server, Git = every user has full copy.)
- What are the process templates?
- What is Continuous Integration?
- What is a work item?
