## Repository Overview
 
```
JayWiki/
│
├── .github/
│   └── workflows/
│       ├── azure-static-web-apps-ashy-tree-0238aca0f.yml   # Frontend CI/CD
│       └── main_jaywiki-api-ms.yml                          # Backend CI/CD
│
├── Backend/                          # ASP.NET Core Web API (.NET 10)
│
├── frontend/                         # Angular 17+ SPA
│
├── Docs/                             # Project documentation
│
├── .env.example                      # Environment variable template
├── .gitignore
├── LICENSE
└── README.md
```
 
---
 
## Backend
 
```
Backend/
│
├── Controllers/
│   ├── AuthController.cs             # POST /api/auth/register, login, link
│   ├── AwardsController.cs           # Awards CRUD (event-scoped + user-scoped)
│   ├── CourseCatalogController.cs    # GET/POST/PUT/DELETE /api/courses
│   ├── CoursesController.cs          # Student enrollment CRUD
│   ├── EventMediaController.cs       # Event media upload and delete
│   ├── EventRegistrationsController.cs  # Register and unregister for events
│   ├── EventsController.cs           # Events CRUD
│   ├── ProjectBaseController.cs      # Shared base: GetCurrentUserAsync(), role helpers
│   ├── ProjectCollaboratorsController.cs  # Add and remove project collaborators
│   ├── ProjectMediaController.cs     # Project media upload and delete
│   ├── ProjectsController.cs         # Projects CRUD + trending topics
│   ├── SocialsController.cs          # Social links CRUD
│   ├── TopicsController.cs           # Project topic tags CRUD
│   └── UsersController.cs            # User profile, identity, and image endpoints
│
├── Data/
│   └── ApplicationDbContext.cs       # EF Core DbContext with all entity sets and relationships
│
├── Migrations/                       # EF Core migration history
│   ├── 20260322065314_InitialCreate
│   ├── 20260404193013_AddUserProfileImage
│   ├── 20260404203229_RenameClassToCourse
│   ├── 20260404205725_AddProjectUserOwnershipAndType
│   ├── 20260405012757_AddProjectCollaborators
│   ├── 20260405020913_AddCourseCatalogAndUserRole
│   ├── 20260405035215_AddUserIdentities
│   ├── 20260419032609_RemoveJobs
│   ├── 20260419205537_MakeAwardEventIdOptional
│   └── ApplicationDbContextModelSnapshot.cs
│
├── Models/
│   ├── Award.cs
│   ├── Course.cs
│   ├── CourseCatalog.cs
│   ├── Event.cs
│   ├── EventMedia.cs
│   ├── EventRegistration.cs
│   ├── JwtSigningConfig.cs           # Local JWT signing key config (DI singleton)
│   ├── Project.cs
│   ├── ProjectCollaborator.cs
│   ├── ProjectMedia.cs
│   ├── Social.cs
│   ├── Topic.cs
│   ├── User.cs
│   └── UserIdentity.cs               # Per-provider identity (google / microsoft / local)
│
├── Services/
│   └── BlobStorageService.cs         # Azure Blob Storage upload, delete, container management
│
├── appsettings.json                  # Base configuration (no secrets)
├── Backend.csproj
├── Backend.http                      # VS Code HTTP test file
└── Program.cs                        # App bootstrap, auth schemes, CORS, middleware pipeline
```
 
---
 
## Frontend
 
```
frontend/
│
├── public/
│   ├── jaywiki.png                   # App logo
│   ├── favicon.ico
│   └── staticwebapp.config.json      # SPA fallback routing for Azure Static Web Apps
│
├── src/
│   │
│   ├── app/
│   │   │
│   │   ├── core/
│   │   │   ├── guards/
│   │   │   │   └── auth.guard.ts             # Redirects unauthenticated users to /login
│   │   │   ├── interceptors/
│   │   │   │   └── auth.interceptor.ts       # Attaches Bearer token per provider on every API request
│   │   │   ├── models/
│   │   │   │   └── models.ts                 # Shared TypeScript interfaces (User, Project, Course, Event…)
│   │   │   ├── nav/
│   │   │   │   ├── nav.html                  # Top navigation bar
│   │   │   │   └── nav.ts                    # Nav component (auth state, avatar, links)
│   │   │   └── services/
│   │   │       ├── api.service.ts            # authHeaders() helper used by all feature components
│   │   │       └── auth.service.ts           # OAuth flows, session restore, local auth, currentUser$
│   │   │
│   │   ├── features/
│   │   │   ├── award-detail/
│   │   │   │   ├── award-detail.html
│   │   │   │   └── award-detail.ts           # Public award detail page
│   │   │   ├── courses/
│   │   │   │   ├── course-catalog-detail.html
│   │   │   │   ├── course-catalog-detail.ts  # Public course detail with enrollment list
│   │   │   │   ├── courses.html
│   │   │   │   └── courses.ts                # Public course catalog browser
│   │   │   ├── dashboard/
│   │   │   │   ├── admin-panel.html
│   │   │   │   ├── admin-panel.ts            # Instructor/admin tab panel (courses, events, awards)
│   │   │   │   ├── dashboard.html
│   │   │   │   ├── dashboard.ts              # Student portfolio + public student profile page
│   │   │   │   └── dashboard.css
│   │   │   ├── events/
│   │   │   │   ├── event-detail.html
│   │   │   │   ├── event-detail.ts           # Public event detail, registration, media upload
│   │   │   │   ├── events.html
│   │   │   │   └── events.ts                 # Public events browser
│   │   │   ├── explore/
│   │   │   │   ├── explore.html
│   │   │   │   └── explore.ts                # Global search across projects, students, courses
│   │   │   ├── login/
│   │   │   │   ├── login.html
│   │   │   │   ├── login.ts                  # OAuth + local auth login/register page
│   │   │   │   └── login.css
│   │   │   ├── my-courses/
│   │   │   │   ├── course-detail.html
│   │   │   │   ├── course-detail.ts          # Authenticated course enrollment detail
│   │   │   │   ├── my-courses.html
│   │   │   │   └── my-courses.ts             # Authenticated course enrollment list + enroll modal
│   │   │   ├── my-events/
│   │   │   │   ├── my-events.html
│   │   │   │   └── my-events.ts              # Authenticated registered events list + unregister
│   │   │   ├── my-projects/
│   │   │   │   ├── my-projects.html
│   │   │   │   ├── my-projects.ts            # Authenticated project list; owns all state and API calls
│   │   │   │   ├── project-detail.html
│   │   │   │   ├── project-detail.ts         # Public + authenticated project detail page
│   │   │   │   ├── project-form-modal.html
│   │   │   │   └── project-form-modal.ts     # Create/edit modal; communicates via @Input/@Output
│   │   │   └── projects/
│   │   │       ├── projects.html
│   │   │       └── projects.ts               # Public ECS projects gallery (all students)
│   │   │
│   │   ├── app.config.ts                     # Angular providers (router, HTTP client, OAuth)
│   │   ├── app.routes.ts                     # All application routes
│   │   ├── app.ts                            # Root app component
│   │   └── app.css
│   │
│   ├── environments/                         # Auto-generated by set-env.mjs — do not edit manually
│   │   ├── environment.ts                    # Production environment values
│   │   └── environment.development.ts        # Development environment values
│   │
│   ├── index.html                            # App shell
│   ├── main.ts                               # Bootstrap + tryRestoreSession() on startup
│   └── styles.css                            # Global styles and Tailwind imports
│
├── angular.json                              # Angular CLI project configuration
├── package.json
├── set-env.mjs                               # Reads .env and generates environment files pre-build
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.app.json
└── tsconfig.spec.json
```
 
---
 
## Docs
 
```
Docs/
│
├── ERD/
│   ├── DB_SCHEMA.md                  # Full entity relationship diagram and schema reference
│   └── OLD/                          # Archived early schema drafts
│
├── FUTURE/
│   ├── FUTURE_IMPLEMENTATIONS.md     # Master index of all deferred features
│   ├── FUTURE_ADMIN_PAGE.md          # Admin UI planning
│   ├── FUTURE_APIs.md                # External API integration ideas
│   └── FUTURE_REQUEST_SYSTEM.md      # Student-to-admin request system planning
│
├── LESSONS_LEARNED.md                # Non-obvious gotchas and technical decisions
├── oauthauthenticationflow.md        # Authentication flow diagrams (all three providers)
├── projectsetup.md                   # Comprehensive project setup guide
├── systemarchitecture.md             # System architecture diagram and Azure infrastructure
└── techstack.md                      # Full tech stack reference with cost breakdown
```
 
---
 
## CI/CD Workflows
 
```
.github/workflows/
│
├── azure-static-web-apps-ashy-tree-0238aca0f.yml
│   # Triggered on push to main
│   # Runs set-env.mjs, builds Angular, deploys to Azure Static Web Apps
│   # Output location: dist/frontend/browser
│
└── main_jaywiki-api-ms.yml
    # Triggered on push to main
    # Builds and publishes ASP.NET Core app, deploys to Azure App Service
```
 
---
 
## Key Architectural Patterns
 
| Pattern | Where |
|---------|-------|
| **Standalone Angular components** | All feature components — no NgModules |
| **Owner-state pattern** | `MyProjects` owns all HTTP calls and state; `ProjectFormModal` communicates via `@Input`/`@Output` |
| **Multi-scheme JWT selector** | `Program.cs` — routes token validation by `iss` claim to Google, Microsoft, or Local scheme |
| **Provider-scoped identity lookup** | `ProjectBaseController.GetCurrentUserAsync()` — always queries by both `Provider` AND `ProviderEmail` |
| **Best-effort blob cleanup** | Upload new blob first, persist URL, then delete old blob — never delete before saving |
| **NoAction cascade on Project FKs** | Avoids SQL Server multiple-cascade-path error (1785); deletion handled at the application layer |