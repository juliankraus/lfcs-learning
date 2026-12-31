# LFCS Study Material

Summary, exercises and solutions for the **Linux Foundation Certified System Administrator (LFCS)**.
The structure follows the five official exam domains with their 34 competencies (as of December 2026).

## Start here

1. Set up the [lab](summary/00-exam-and-lab.md#setting-up-the-lab).
2. Open [chapter 4](summary/04-essential-commands.md).
3. Read **one** section, do **one** exercise, tick it off in [progress.md](progress.md).

That is enough for one session.

## Contents

| Domain | Weight | Summary | Exercises | Solutions |
|---|---|---|---|---|
| Operations Deployment | 25% | [Chapter 1](summary/01-operations-deployment.md) | [Exercises 1](exercises/01-operations-deployment.md) | [Solutions 1](solutions/01-operations-deployment.md) |
| Networking | 25% | [Chapter 2](summary/02-networking.md) | [Exercises 2](exercises/02-networking.md) | [Solutions 2](solutions/02-networking.md) |
| Storage | 20% | [Chapter 3](summary/03-storage.md) | [Exercises 3](exercises/03-storage.md) | [Solutions 3](solutions/03-storage.md) |
| Essential Commands | 20% | [Chapter 4](summary/04-essential-commands.md) | [Exercises 4](exercises/04-essential-commands.md) | [Solutions 4](solutions/04-essential-commands.md) |
| Users and Groups | 10% | [Chapter 5](summary/05-users-and-groups.md) | [Exercises 5](exercises/05-users-and-groups.md) | [Solutions 5](solutions/05-users-and-groups.md) |
| Mock exam (all domains) | | | [Mock exam](exercises/06-mock-exam.md) | [Mock exam solutions](solutions/06-mock-exam.md) |

Also:

- [Exam, strategy and lab setup](summary/00-exam-and-lab.md): read this first
- [Cheat sheet](cheatsheet.md): the most important commands at a glance
- [Progress](progress.md): checklist of all exercises

## Recommended order

The official order is not the best one for learning. If you are starting from scratch, this works better:

```mermaid
flowchart LR
  L["Lab"] --> A["4 Essential<br/>Commands"] --> B["5 Users<br/>and Groups"] --> C["3 Storage"] --> D["2 Networking"] --> E["1 Operations<br/>Deployment"] --> M["Mock exam"]
```

1. [Exam and lab](summary/00-exam-and-lab.md): set up the lab and take a snapshot
2. Essential Commands (chapter 4), because shell basics and systemd are needed everywhere
3. Users and Groups (chapter 5)
4. Storage (chapter 3)
5. Networking (chapter 2)
6. Operations Deployment (chapter 1)
7. Mock exam under time pressure, 2 hours

## How a section works

The sections in the summaries follow the same order. Parts that are not needed are left out:

| Part | What to do with it |
|---|---|
| Diagram | Look at it first. It shows the idea. |
| **Start here** | Learn these few commands. Skip the rest on the first pass. |
| Details | Type the commands while you read. |
| **Pitfalls** | Typical mistakes. Read them before the exercise. |
| Reference (folded) | Open it only when you need it. |
| **Practise now** | Do the exercise **without** the solution, then compare. |

## Conventions

- `#` at the start of a line in code blocks is a comment. Almost all commands need root privileges (`sudo -i`).
- **Debian/Ubuntu** and the **RHEL family** (Rocky, Alma, Fedora) are listed separately where they differ.
- `<value>` is a placeholder.
