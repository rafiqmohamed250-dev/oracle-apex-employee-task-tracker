# Employee Task Tracker

A small task-management application built with Oracle APEX and Oracle Database.

## Features

- Create and edit tasks
- Assign tasks to employees
- Set task priority
- Track task status
- Manage due dates
- Interactive reports
- Dashboard cards
- Status chart

## Technologies

- Oracle APEX
- Oracle SQL
- PL/SQL

## Database

The application uses the `APEX_TASKS` table with the following fields:

| Field | Description |
|---|---|
| TASK_ID | Unique task identifier |
| TASK_TITLE | Task name |
| ASSIGNED_TO | Employee responsible for the task |
| PRIORITY | Low, Medium, or High |
| STATUS | Pending, In Progress, or Completed |
| DUE_DATE | Task due date |
| CREATED_AT | Creation date |

## APEX Pages

1. Dashboard
2. Tasks - Interactive Report
3. Task Form

## Setup

1. Open an Oracle APEX workspace.
2. Go to **SQL Workshop → SQL Commands**.
3. Run `database/setup.sql`.
4. Create an APEX application.
5. Add an Interactive Report using `APEX_TASKS`.
6. Add a Form for inserting and editing tasks.
7. Add Dashboard cards and a chart using the queries in `setup.sql`.

## Project

Employee Task Tracker is a compact example of a database-driven business application using Oracle APEX.
