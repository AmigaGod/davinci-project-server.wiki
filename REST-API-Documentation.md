This page describes the backend API endpoints.

GET /projects
Returns a list of all Resolve projects.

POST /delete/<project_id>
Deletes a project if it is not locked.

GET /locks
Returns lock state for all projects.

POST /lock/<project_id>
Locks a project.
Body: { "user": "username" }

POST /unlock/<project_id>
Unlocks a project.

GET /metadata/<project_id>
Returns metadata for a specific project.

If you want, I can also generate:
- A Troubleshooting page
- A FAQ page
- A “How to package as AppImage/Flatpak” page
- A “Studio Deployment Guide” page
Just tell me what you want next.
