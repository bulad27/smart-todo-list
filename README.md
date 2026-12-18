# Smart To-Do List

A prototype to-do app for the Performance Innovative Task on user modeling and user autonomy. One system supports two user types and behaves differently for each.

## How to run

Open `index.html` in any modern browser. No install or server needed. Data is saved in the browser (localStorage).

## Core features

- Add, edit, delete, and complete tasks
- Pending and completed task lists
- Daily summary report (plus weekly summary for the Structured Planner)
- Two user types that change how the app behaves
- Accept, modify, or reject every suggestion. Nothing is applied automatically.

## User types

| | Structured Planner | Flexible Explorer |
|---|---|---|
| Who | Student with fixed deadlines | Freelancer or creative with irregular days |
| Goal | Never miss a due date | Steady progress without pressure |
| Task form | Due date required | Due date optional |
| Task order | Deadline and importance score | Shortest task first |
| Suggestions | "Do this first" priority, check-in reminder | Task that fits available time and time of day, first step for tasks that keep waiting |
| Summary | Daily, weekly chart, overdue list | Daily, wins, best time of day, stuck tasks |

## How recommendations work (rules-based, simulated AI)

- **Priority score:** urgency from days until due (overdue ranks highest) plus 2 x importance.
- **Time-fit:** tasks whose estimate fits the minutes the user has. Before noon it prefers higher importance. After noon it prefers shorter tasks.
- **Stuck tasks:** pending tasks created 3 or more days ago.
- **Reminder:** offered when tasks are due today or tomorrow.

## User autonomy

Each suggestion has three choices: accept, modify (pick a different task, time, or wording), or "No thanks". The summary page logs every decision so testers can see how often users accepted, modified, or rejected suggestions.

## Files

- `index.html` - the whole app (HTML, CSS, JavaScript)
- `README.md` - this file

## Group members

- (Enerio, Calo, Galendez, Pepito, Tuazon)
