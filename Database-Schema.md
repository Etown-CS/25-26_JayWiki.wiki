JayWiki uses Azure SQL Database with Entity Framework Core (code-first migrations). The schema contains 14 entities covering users, authentication identities, projects, courses, events, and media.
 
> 📄 **Full document:** [`Docs/ERD/DB_SCHEMA.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/ERD/DB_SCHEMA.md) — includes the complete Mermaid ERD, all entity attributes, relationship notes, constraint details, and the full API endpoint reference.
 
---
 
## Entity Overview
 
| Entity | Description |
|--------|-------------|
| `USER` | Core user record — name, role, profile image |
| `USER_IDENTITY` | Per-provider identity (google / microsoft / local) with email and optional BCrypt hash |
| `SOCIAL` | Social profile links attached to a user |
| `COURSE_CATALOG` | Instructor-managed canonical course reference (code, name, department, credits) |
| `COURSE` | Student enrollment record — links a user to a catalog entry for a specific semester |
| `PROJECT` | Student project with type, status, dates, GitHub/demo URLs, and optional course association |
| `PROJECT_COLLABORATOR` | Junction table linking additional students to a project |
| `PROJECT_MEDIA` | Images, videos, and links attached to a project |
| `TOPIC` | Technology/topic tags attached to a project |
| `EVENT` | Campus event with category and date |
| `EVENT_REGISTRATION` | Junction table linking users to events they are registered for |
| `EVENT_MEDIA` | Images, videos, and links attached to an event |
| `AWARD` | Award optionally linked to a user and/or an event |
 
---
 
## Key Relationships
 
```
USER ──────< USER_IDENTITY         One-to-Many (one user, multiple providers)
USER ──────< COURSE                One-to-Many (enrollment records)
USER ──────< PROJECT               One-to-Many (direct ownership via UserId)
USER ──────< PROJECT_COLLABORATOR  One-to-Many
USER ──────< EVENT_REGISTRATION    One-to-Many
 
COURSE_CATALOG ────< COURSE        One-to-Many
COURSE ────< PROJECT               One-to-Many (optional — projects can be standalone)
 
PROJECT ───< TOPIC                 One-to-Many
PROJECT ───< PROJECT_MEDIA         One-to-Many
PROJECT ───< PROJECT_COLLABORATOR  One-to-Many
 
EVENT ─────< EVENT_REGISTRATION    One-to-Many
EVENT ─────< EVENT_MEDIA           One-to-Many
EVENT ─────< AWARD                 One-to-Many (optional link)
```
 
---
 
## Authorization Model
 
| Role | Assigned By | Key Permissions |
|------|-------------|-----------------|
| `student` | Default on registration | Manage own profile, projects, courses, events, socials |
| `instructor` | Manual DB assignment | All student permissions + manage course catalog, events, awards |
| `admin` | Manual DB assignment | All instructor permissions |
 
### Project Access
 
| Action | Owner | Collaborator | Public |
|--------|-------|--------------|--------|
| View | ✅ | ✅ | ✅ |
| Create | ✅ | ❌ | ❌ |
| Edit | ✅ | ✅ | ❌ |
| Delete | ✅ | ❌ | ❌ |
| Add/remove collaborators | ✅ | ❌ | ❌ |
 
---
 
## Important Constraints
 
| Constraint | Detail |
|------------|--------|
| `USER_IDENTITY(Provider, ProviderEmail)` | Composite unique index — prevents duplicate identities per provider |
| `COURSE_CATALOG.CourseCode` | Unique — always stored uppercase |
| `PROJECT_COLLABORATOR(ProjectId, UserId)` | Composite unique index |
| `EVENT_REGISTRATION(UserId, EventId)` | Composite unique index |
| `PROJECT.UserId` → NoAction | Avoids SQL Server multiple-cascade-path error (1785) |
| `PROJECT.CourseId` → NoAction | Deleting a course does not delete projects |
 
---
 
## Migration History
 
| Migration | Key Changes |
|-----------|-------------|
| `InitialCreate` | USER, SOCIAL, CLASS, PROJECT, PROJECT_MEDIA, TOPIC, EVENT, EVENT_REGISTRATION, EVENT_MEDIA, AWARD |
| `AddUserProfileImage` | Added `ProfileImageUrl` to USER |
| `RenameClassToCourse` | Renamed CLASS → COURSE throughout |
| `AddProjectUserOwnershipAndType` | Added `UserId` and `ProjectType` to PROJECT; made `CourseId` optional |
| `AddProjectCollaborators` | Added PROJECT_COLLABORATOR table |
| `AddCourseCatalogAndUserRole` | Added COURSE_CATALOG; added `Role` to USER; split course into catalog + enrollment |
| `AddUserIdentities` | Added USER_IDENTITY; removed `Email` and `AuthProvider` from USER |
| `RemoveJobs` | Removed Jobs table |
| `MakeAwardEventIdOptional` | Made `EventId` nullable on AWARD; added optional `UserId` |
 