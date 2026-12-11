# Experiment 2 – Introduction to JIRA, its Uses, and JIRA Schemes

## Aim
To understand what JIRA is, what it is used for, and what schemes are in JIRA.

## What is JIRA?
- JIRA is a tool made by **Atlassian** to **track work**: bugs, tasks, user stories, and projects.
- The name comes from "Gojira" (Japanese for Godzilla).
- Teams use it to plan work, assign it to people, track progress and finish on time.
- Available as **JIRA Cloud** (online) and **Data Center** (company's own server).
- Products: **Jira Software** (software teams), **Jira Service Management** (support/helpdesk), **Jira Work Management / Core** (business teams).

## Uses of JIRA
- **Bug tracking:** log a bug, assign it, track until fixed.
- **Issue tracking:** every piece of work is one "issue".
- **Project management:** plan sprints, set deadlines.
- **Agile support:** Scrum boards, Kanban boards, backlog, sprints, burndown chart.
- **Workflows:** work moves through steps (To Do → In Progress → Done).
- **Reports and dashboards:** velocity, sprint report, created vs resolved issues.
- **Search (JQL):** JIRA Query Language to find issues, e.g. `project = LIB AND status = "In Progress"`.
- **Integration:** Confluence, Bitbucket, GitHub, Slack, Jenkins.
- **Permissions and notifications:** control who can do what, and who gets emails.

## Basic JIRA terms
| Term | Meaning |
|---|---|
| Project | A group of issues (e.g., Library System) |
| Issue | One unit of work (bug, task, story…) |
| Workflow | Steps an issue goes through |
| Board | Visual view of issues (Scrum/Kanban) |
| Sprint | A fixed time period (1–4 weeks) of work |
| Backlog | List of work not started yet |
| Epic | A big feature made of many stories |

## JIRA Schemes
A **scheme** is a set of rules that you build once and **reuse across many projects**. This saves time: change the scheme once, all projects using it change.

| Scheme | What it controls |
|---|---|
| **Issue Type Scheme** | Which issue types (Bug, Task, Story…) a project can use |
| **Workflow Scheme** | Which workflow each issue type follows |
| **Issue Type Screen Scheme** | Which screen (set of fields) is used for each issue type |
| **Screen Scheme** | Which screen is used for Create, Edit, View operations |
| **Field Configuration Scheme** | Which fields are required, optional, hidden, and their descriptions |
| **Permission Scheme** | Who can create, edit, delete, assign, transition issues |
| **Notification Scheme** | Who gets an email when something happens (created, assigned, commented) |
| **Issue Security Scheme** | Who can see sensitive issues |

### How they connect (simple picture)
```
Project
 ├── Issue Type Scheme ........ which types exist
 ├── Workflow Scheme .......... which workflow per type
 ├── Issue Type Screen Scheme . which screens per type
 │     └── Screen Scheme ...... create / edit / view screens
 │            └── Screen ...... list of fields
 ├── Field Config Scheme ...... required / hidden fields
 ├── Permission Scheme ........ who can do what
 └── Notification Scheme ...... who gets emails
```

## Practical steps (do these in JIRA and take screenshots)
1. Go to https://www.atlassian.com/software/jira → **Get it free** → sign up (free plan).
2. Create a site name, e.g. `yourname.atlassian.net`.
3. **Create a project:** Projects → Create project → choose **Scrum** → *Team-managed* or *Company-managed*. Name it `Library System`, key `LIB`.
   - Use **Company-managed** if you need to show schemes (team-managed projects don't use shared schemes).
4. **View schemes:** Settings (gear icon) → **Issues** → in the left menu you will see: Issue types, Issue type schemes, Workflows, Workflow schemes, Screens, Screen schemes, Issue type screen schemes, Field configurations, Permission schemes, Notification schemes.
5. Open **Issue type schemes** → note the default scheme and which projects use it. Take a screenshot.
6. Open **Workflow schemes** → click a scheme → see which workflow is assigned to which issue type. Screenshot.
7. Open **Permission schemes** → open Default → screenshot the permissions list.
8. Open **Notification schemes** → screenshot.
9. Paste screenshots in your record with one line under each.

> If you cannot get Company-managed projects on the free plan, take screenshots of the schemes pages under Settings → Issues and describe the rest in theory.

## Result
JIRA and its uses were studied and the different schemes were understood.

## Viva questions
- What is JIRA used for?
- What is a scheme? Why use schemes? (Reuse the same rules across many projects.)
- Difference between workflow and workflow scheme? (Workflow = steps. Scheme = which workflow goes with which issue type.)
- What is JQL?
- Scrum vs Kanban board?
