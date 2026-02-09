This page documents the database structure used by the GUI.

Resolve Project Table
DaVinci Resolve stores projects in:
sm_project
Important fields:
- id
- name
- created_at
- updated_at
- last_opened_by (added by this project)

Lock Table
The GUI adds a custom table:
project_lock
Fields:
- project_id
- locked_by
- locked_at
Used to track project usage and prevent unsafe actions.

Relationships
project_lock.project_id references sm_project.id
