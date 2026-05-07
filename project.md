# Power BI Reporting Project Direction: Planner Boards Reporting

## Goal

Create a Power BI reporting solution that provides visibility into the two Planner boards:

- Ad Hoc Board
- Execution Board

The reporting should help the team understand progress, status, workload, capacity, ownership, blockers, and overall delivery health across both boards.

## Important Starting Context

There are existing tables, visuals, and model objects in the current Power BI files. These can be deleted or reworked as needed.

Please treat this as a start-from-scratch reporting build.

I have added the relevant Planner datasets into the semantic model layer. Those datasets can also be optimized, renamed, reshaped, or remodeled as you see fit to support a clean and reliable reporting solution.

## Expected Outcome

Build a dashboard and semantic model that allow the team to answer questions such as:

- What work is currently in progress?
- What work is complete?
- What work is blocked, late, or at risk?
- Who owns which work items?
- How much capacity is assigned by person or team?
- How are tasks distributed across the Ad Hoc and Execution boards?
- What is the status of work by bucket, priority, assignee, due date, and board?
- What trends or patterns should leadership and the team be aware of?

## Reporting Direction

Create a clean, easy-to-use Power BI report with pages focused on:

### Executive / Team Summary

Provide a high-level view of overall delivery health across both Planner boards.

Include summary metrics such as total tasks, completed tasks, open tasks, overdue tasks, blocked or at-risk work, and completion progress.

### Board Comparison

Show the Ad Hoc and Execution boards side by side so users can compare workload, status, progress, and ownership.

### Progress and Status

Show work by status, bucket, priority, due date, percent complete, and completion state.

Make it easy to identify what is done, what is in progress, what has not started, and what needs attention.

### Capacity and Ownership

Show workload by assignee, team member, board, bucket, and status.

The goal is to help identify capacity concerns, uneven workload, and where follow-up may be needed.

### Due Dates and Aging

Show overdue work, upcoming due dates, aging tasks, stale items, and tasks without clear due dates where applicable.

### Detail / Drillthrough View

Provide a task-level detail page where users can filter and review individual Planner items, including board, bucket, title, assignee, status, due date, completion state, and other useful metadata.

## Model Direction

Use the existing semantic model as a starting point only.

Please review the datasets and structure the model in the way that best supports reporting. Optimize table names, relationships, calculated fields, measures, and any supporting date or lookup tables as needed.

The goal is a clean, maintainable semantic model that can support future reporting enhancements.

## Design Direction

Keep the report simple, professional, and team-friendly.

Prioritize clarity over complexity. Use consistent naming, intuitive filters, and visuals that make it easy to understand progress and workload quickly.

Include slicers or filters for board, assignee, bucket, status, priority, due date range, and completion state where useful.

## Deliverables

Please provide the local Power BI project files needed for continued development and handoff, including the dashboard/report and semantic model files.

The final output should be something a local Power BI developer can maintain, enhance, and publish as needed.