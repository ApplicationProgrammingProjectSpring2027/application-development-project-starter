# Instructor script: First 90-minute meeting

**Goal:** Students understand the course workflow, explore the starter package, and begin Assignment 1 with their teams.

**Before class:** Confirm team arrangements, repository ownership and visibility, which GitHub Project template to use, submission method and deadline, and instructor access. Have the starter repository and a demonstration repository ready.

## 0–10 minutes — Welcome and course introduction

**Say:**

> Welcome to the Application Development Project. In this course, you will work as a team to develop an application and make your work understandable to others. That includes planning, documenting decisions, reviewing changes, and tracking progress—not just writing code.
>
> Today we will set up the foundations for that work. By the end, you should know where your project information belongs and how an idea becomes a reviewed change.

**Ask:** “What experience do you already have with GitHub or working on a shared software project?”

Take a few responses. Explain the confirmed course expectations and how teams will be formed.

## 10–20 minutes — Introduce the project workflow

**Show:** A simple workflow on screen:

`Requirement → Issue → Project board → Branch → Commit → Pull request → Review → Merge → Done`

**Say:**

> A requirement describes a need. An issue makes a piece of work visible. The project board helps us see its priority, owner, and status. A branch keeps changes separate until the team reviews them. A pull request brings the changes back for review and merging.
>
> Done means more than “I wrote the code.” The team should be able to check the acceptance criteria and understand what changed.

**Ask:** “What could go wrong if a task has no owner or no clear definition of done?”

## 20–30 minutes — Tour the starter package

**Show:** The [starter repository](https://github.com/ApplicationProgrammingProjectSpring2027/application-development-project-starter).

**Say:**

> This repository is a starting point, not your finished project. Each team will create its own copy and replace the prompts with its own information.

Point out:

- `README.md`: project overview and eventually setup and testing instructions.
- `docs/project-plan.md` and `docs/requirements.md`: scope, milestones, user needs, and acceptance criteria.
- `docs/team-agreement.md`: responsibilities and working practices.
- `docs/architecture.md` and `docs/delivery.md`: decisions and eventual handover.
- Issue templates: a consistent way to describe tasks and bugs.

**Ask:** “Where would you record a decision about how your team reviews pull requests?”

**Expected answer:** `docs/team-agreement.md`.

## 30–40 minutes — Demonstrate team setup

**Show:** `docs/student-setup.md` and the starter repository’s **Use this template** flow.

**Say:**

> One person creates the team repository; the team works in that shared copy. Do not edit the shared starter. Repository access and GitHub Project access are separate, so check both.

Explain the confirmed organization, visibility, project-template, and access choices. Demonstrate where to create or link a GitHub Project without creating duplicate team repositories.

**Check:** Ask students to sign in and open the starter. Note anyone with access problems for follow-up.

## 40–55 minutes — Teams begin their project

**Say:**

> In your teams, identify the problem you want to address, who experiences it, and one possible outcome. You do not need a complete solution today.

**Team activity:**

1. Introduce yourselves and choose who will create the shared repository and project.
2. Draft one or two sentences each for the problem, users, and proposed solution.
3. Start the team README and discuss who will be responsible for initial setup.

Circulate and ask: “Who is the user?” and “What problem are they trying to solve?”

**If access is blocked:** Have the team draft its answers locally or in a shared note while the instructor resolves permissions.

## 55–70 minutes — Requirements, issues, and the board

**Show:** `docs/requirements.md` and the task issue template.

**Say:**

> A useful issue describes a piece of work and how we will recognize success. For example: “As a visitor, I want to see the service opening hours so that I know when to visit.” An acceptance criterion might be: “The opening hours are visible on the home page.”

Demonstrate creating an issue, adding it to a project, assigning it, and setting its priority and status.

**Team activity:** Draft two real issues from your project idea. Give each a title, description, and observable acceptance criteria. Discuss which is higher priority.

Explain that Assignment 1 asks teams to build an initial backlog of **5–10 issues**. The project should have **Backlog, Ready, In progress, In review, and Done** statuses, and **High, Medium, and Low** priorities, unless course instructions specify otherwise.

## 70–82 minutes — Demonstrate review and merge

**Show:** A prepared demonstration issue and branch.

**Say:**

> Choose an issue, assign it, and move it to In progress. Make the change on a branch, commit it, and open a pull request. In the description, write something like `Closes #12` using the relevant issue number.

Show the pull request’s changes and review area.

> Another team member reviews the work against the issue and gives constructive feedback. After approval, merge the pull request. Check that the issue is closed **and** the project item is Done; the board may need a manual update.

A small documentation change is sufficient for the workflow demonstration; students do not need a finished application feature.

## 82–90 minutes — Assignment and closing

**Say:**

> For Assignment 1, complete the individual GitHub learning activities and then work with your team. Use the starter documents to describe your project, create your board and initial issues, and complete one issue through a reviewed and merged pull request.
>
> Submit your team repository and GitHub Project URLs using the course submission method. Make sure I can access both.

State the confirmed deadline and submission location. Ask students to leave with:

- A team and an identified repository creator.
- An initial project problem and user.
- A draft issue with an acceptance criterion.
- Any access problems reported to the instructor.

**Exit question:** “What is the difference between closing an issue and moving its project item to Done?”
