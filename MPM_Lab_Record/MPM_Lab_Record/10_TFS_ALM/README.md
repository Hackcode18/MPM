# Experiment 10 – Application Life Cycle Management (ALM) using TFS

## Aim
To understand how TFS (Azure DevOps) manages a software application from idea to release and maintenance.

## What is ALM?
- **Application Life Cycle Management** = managing an application through its **whole life**: planning, building, testing, releasing, and maintaining it, with tools, people and processes together.
- ALM covers **governance, development, operations**.

## ALM stages and how TFS supports each
| ALM stage | What happens | TFS / Azure DevOps feature |
|---|---|---|
| 1. **Plan / Requirements** | Collect requirements, make backlog, plan sprints | **Boards**: Epics, Features, User Stories, Backlog, Sprints |
| 2. **Design / Develop** | Write code, review it | **Repos**: Git or TFVC, branches, pull requests, code review |
| 3. **Build** | Compile code, run unit tests on every check-in (CI) | **Pipelines → Build** |
| 4. **Test** | Manual and automated testing, bug logging | **Test Plans**: test cases, test suites, run tests, create bugs |
| 5. **Release / Deploy** | Move build to Dev → QA → Production | **Pipelines → Releases** (approvals, stages) |
| 6. **Operate / Monitor** | Watch the live app, collect feedback | Integration with Application Insights, dashboards |
| 7. **Maintain** | Fix bugs, add changes | Bugs and change requests in Boards, back to step 1 |

```
 Plan ──► Develop ──► Build ──► Test ──► Release ──► Operate
   ▲                                                    │
   └──────────── feedback, bugs, new requests ◄─────────┘
```

## Practical – do this in Azure DevOps (https://dev.azure.com) and take screenshots

### Step 1: Create project
- New project → `LibrarySystem` → Git → **Agile** process → Create.

### Step 2: Plan (Boards)
1. Boards → **Work items** → **New Work Item** → **Epic**: `Book Issue and Return`.
2. Add **User Story**: `As a librarian I want to issue a book`. Assign it, set story points.
3. Add **Task** under the story: `Create Loan table`. Add a **Bug**: `Fine wrong for late return`.
4. Boards → **Sprints** → set sprint dates → drag stories into the sprint.
5. Boards → **Boards** → move cards: New → Active → Resolved → Closed.
**Screenshots:** backlog, sprint board.

### Step 3: Develop (Repos)
1. Repos → **Files** → **Initialize** with a README (or push a small project from Visual Studio / Git).
2. Create a **branch**: `feature/issue-book`.
3. Edit a file, commit. When committing, write `#1` (work item ID) in the message to **link the commit to the work item**.
4. Create a **Pull Request** → add a reviewer → **Complete** (merge).
**Screenshots:** repo files, commits, pull request.

### Step 4: Build (Pipelines)
1. Pipelines → **Create Pipeline** → Azure Repos Git → choose your repo → choose a template (e.g., *ASP.NET*, *Node.js*, *Starter pipeline*).
2. Save and run. The pipeline compiles the code and runs tests.
3. Turn on **Continuous Integration** (the trigger on the main branch). Now every check-in starts a build.
**Screenshots:** pipeline YAML, successful run.

### Step 5: Test (Test Plans)
1. Test Plans → **New Test Plan** → `Library Sprint 1`.
2. Add **Test Suite** → **New test case**: `Issue book to valid member` with steps and expected results.
3. **Run** the test case → mark Pass/Fail. For a fail, click **Create bug**.
**Screenshots:** test plan, test run result.

### Step 6: Release (Pipelines → Environments / Releases)
1. Pipelines → **Environments** → create `Dev`, `QA`, `Production`.
2. Add a deploy stage per environment in your pipeline; add **approval** on Production.
**Screenshots:** release stages.

### Step 7: Monitor / Dashboards
1. Overview → **Dashboards** → **Add widget**: Sprint Burndown, Build History, Test Results Trend.
**Screenshot:** dashboard.

> If a feature is locked in the free plan (some pipelines need parallel job approval), screenshot what you can and describe the rest in theory.

## Traceability (important point)
TFS links: **Requirement → Task → Code commit → Build → Test case → Bug → Release**. So for any bug you can see which code change caused it, which build had it and which release it went to.

## Benefits of ALM with TFS
- One place for all stages, so less tool switching.
- Full traceability from requirement to release.
- Faster delivery with automatic build, test and release (CI/CD).
- Better teamwork and visibility (dashboards).
- Better quality because tests and code reviews are part of the flow.

## Result
The application life cycle was managed using TFS: planning, source control, build, test and release.

## Viva questions
- What is ALM? Which stages does it have?
- What is CI/CD?
- What is traceability?
- What is a pull request? A branch?
- Build vs release pipeline?
- Which TFS feature is used for each ALM stage?
