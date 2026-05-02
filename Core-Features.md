## 🔐 Authentication
 
### Multi-Provider Sign-In
Students and faculty can sign in using any of three methods:
 
- 🔵 **Google OAuth** – Personal Google accounts via PKCE code flow
- 🪟 **Microsoft Entra ID** – @etown.edu campus accounts and personal Microsoft accounts (common endpoint)
- 📧 **Email / Password** – Local account with BCrypt-hashed credentials and a backend-issued JWT
All three providers share a single user identity model — the same account can link multiple providers, and a student who signs in with Google and later with their @etown.edu Microsoft account is automatically linked to the same profile.
 
---
 
## 🧭 Navigation & Public Pages
 
### Explore
The landing page for unauthenticated and authenticated users alike. Features a full-text search across projects, students, and courses with facet filters for status, project type, and year. Trending technology tags are surfaced from the most-used project topics across the platform.
 
### Projects
A public gallery of all ECS student projects. Supports search by title, description, topic, and student name. Filterable by project type (academic, research, club, personal) and status (active, completed). Switchable between grid and list view.
 
### Courses
A public catalog of all ECS courses. Searchable by course code, name, and department. Clicking a course opens a detail page showing all enrolled students and their associated projects, filterable by semester.
 
### Events
A public listing of all campus events. Filterable by category (academic, club, sport, other) and searchable by title or description. Each event card shows the date, category, and upcoming status.
 
---
 
## 👤 Student Portfolio
 
### Dashboard
The authenticated student's personal portfolio hub. Displays a full profile including:
 
- Profile photo (uploadable) and display name
- Role badge and linked social profiles
- At-a-glance stats: projects, courses, technologies, events, and awards
- Linked lists of projects, courses, events, and awards with navigation to each detail page
- A tech stack tag cloud derived from all project topics, with frequency-based highlighting
Public profiles are also accessible at `/students/:id` for recruiters and visitors.
 
### Profile Editing
Students can update their display name and upload a new profile photo directly from the dashboard. Profile images are stored in Azure Blob Storage; the old image is automatically cleaned up after a new one is saved.
 
### Social Links
Students can attach social profiles (GitHub, LinkedIn, personal website, and more) to their account. Links are displayed on the public dashboard with platform icons.
 
---
 
## 📁 Projects
 
### My Projects
A full project management interface for authenticated students. Supports creating, editing, and filtering personal projects. Each project can include:
 
- Title, description, type (academic / research / club / personal), and status (active / completed / archived)
- Optional course association linking the project to a specific enrollment
- Start and end dates
- GitHub repository and live demo URLs
- Technology and topic tags
- Project media (images, videos, and external links)
- Collaborators (added by email after the project is created)
### Project Detail
A rich public-facing detail page showing the full project record including the owner profile, collaborator list, topic tags, media, and the owner's related awards and events.
 
---
 
## 🎓 Courses
 
### My Courses
Students can enroll in courses from the department catalog, specifying the semester, year, and instructor. Enrollments are deduplicated and the list is sortable by recency. Clicking a course opens a detail view showing all projects linked to that enrollment.
 
### Course Catalog
A public reference of all ECS courses managed by instructors. Each entry includes the course code, name, department, credits, and description. The catalog detail page shows all enrolled students and their projects, filterable by semester.
 
---
 
## 📅 Events
 
### My Events
A personal list of all events the student has registered for, with the ability to unregister. Upcoming events are highlighted. Links through to the full public event detail page.
 
### Event Detail
The public event page shows the full event description, all registered attendees, any attached awards, and a media gallery (images, videos, and links). Authenticated users can register or unregister directly from this page, and can upload media to the event.
 
---
 
## 🏆 Awards
 
Awards can be attached to a student and optionally linked to an event. They appear on the student's dashboard and on the event detail page. Clicking an award opens a dedicated detail page showing the award title, description, recipient profile, and linked event.
 
---
 
## ⚙️ Admin Panel
 
Instructors and admins have access to an admin panel on their dashboard with three management tabs:
 
### Course Catalog Management
Full create, edit, and delete access to the ECS course catalog. Deletions are blocked if any student enrollments exist for that course.
 
### Event Management
Create, edit, and delete campus events. Each event requires a title, category, and date. Events can be updated at any time.
 
### Award Management
Create and delete awards assigned to specific students. Awards can optionally be linked to an event and include a description and awarded date. Recipients are looked up by their registered email address.
 
---
 
## 🔗 Account Management
 
### Linked Providers
Students can view all login methods linked to their account from the identities panel. Additional providers can be linked, and any provider except the last one can be removed. A primary email can be designated for display purposes.
 
### Account Deletion
Students can delete their own account, which removes their profile, all linked identities, and their profile image from Azure Blob Storage.
 