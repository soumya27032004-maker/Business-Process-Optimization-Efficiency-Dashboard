# Data Dictionary

| Column | Type | Description |
|---|---|---|
| Task ID | Text | Unique identifier for a recorded task-step row |
| Process | Text | Workflow or business process |
| Step | Text | Individual activity within a workflow |
| Department | Text | Department responsible for the workflow |
| Start Time | DateTime | Recorded task-step start timestamp |
| End Time | DateTime | Recorded task-step end timestamp |
| Cost (INR) | Decimal | Fictional estimated cost for the task-step |
| Status | Text | Completed, Pending, or In Progress |
| Owner | Text | Fictional task owner |
| Duration Hours | Decimal | End Time minus Start Time, expressed in hours |
