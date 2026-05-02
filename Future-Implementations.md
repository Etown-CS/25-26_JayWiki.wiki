JayWiki v1.0 was submitted as a capstone project in May 2026. The core feature set is complete and deployed, but a number of enhancements were identified and deferred for future development cycles.
 
> 📄 **Full planning document:** A detailed breakdown of every deferred feature — including schema changes, technical considerations, and complexity estimates — is available in the repository at [`Docs/FUTURE/FUTURE_IMPLEMENTATIONS.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/FUTURE/FUTURE_IMPLEMENTATIONS.md).
 
---
 
## Highlights
 
**Schema & Data**
- Project visibility controls (`public` / `unlisted` / `private`)
- Alumni role and graduation year tracking
- Student bio field on user profiles
- Multi-course support for a single project (junction table)
- Event capacity limits and attendance check-in
**Frontend**
- Jobs and socials dashboard UI (backend endpoints exist — no UI built yet)
- Dark / light mode toggle
- Portfolio PDF export
**Platform**
- Dedicated admin page for user, course, event, and award management
- Student request system for contacting admins through the app
- Email notification system for collaborator invites and event updates
- Instructor endorsements and skill verification
- Bulk data import (CSV/Excel) for courses and student rosters
**Integrations**
- GitHub API — auto-sync repo stats onto project cards
- LinkedIn API — import work history
- Microsoft Graph API — pull course rosters and calendar events from Entra ID
- Power BI Embedded — department analytics dashboard
---
 
## Deferred Backend Endpoints
 
Two backend endpoints were scoped but not implemented due to complexity constraints:
 
| Endpoint | Reason Deferred |
|----------|----------------|
| `DELETE /api/users/{id}` (admin) | Requires manual cascade cleanup across projects, courses, and identities due to SQL Server NoAction cascade constraints |
| `DELETE /api/users/{userId}/courses/{id}` (full UI) | Course unenrollment UI not confirmed complete on the frontend |
