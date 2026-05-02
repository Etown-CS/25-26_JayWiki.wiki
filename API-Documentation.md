The JayWiki backend is a RESTful ASP.NET Core Web API running at:
 
- **Local:** `http://localhost:5227`
All authenticated endpoints require a `Bearer` token in the `Authorization` header. The backend uses a policy-based multi-scheme JWT selector that routes to the correct validation scheme (Google, Microsoft, or Local) by inspecting the `iss` claim on the incoming token.
 
> **Note:** Swagger UI is available at `/swagger` in local development. Due to a breaking change in Swashbuckle v10, some endpoints may not render correctly — use [Postman](https://www.postman.com/) for testing in those cases.
 
---
 
## Authentication
 
### Role Reference
 
| Role | Assigned By | Permissions |
|------|-------------|-------------|
| `student` | Default on registration | Manage own profile, projects, courses, events, socials |
| `instructor` | Manual DB assignment | All student permissions + manage course catalog, events, awards |
| `admin` | Manual DB assignment | All instructor permissions |
 
---
 
## Endpoints
 
### 🔑 Auth — `/api/auth`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | Public | Create a local email/password account |
| POST | `/api/auth/login` | Public | Sign in with email and password; returns a signed JWT |
| POST | `/api/auth/link` | Authenticated | Link a local email/password identity to an existing OAuth account |
 
**POST `/api/auth/register`**
```json
{
  "email": "student@etown.edu",
  "password": "mypassword123",
  "name": "Jane Doe"
}
```
Returns `{ token, userId, name, role }` on success.
 
**POST `/api/auth/login`**
```json
{
  "email": "student@etown.edu",
  "password": "mypassword123"
}
```
Returns `{ token, userId, name, role }` on success. Returns `401` on invalid credentials.
 
**POST `/api/auth/link`**
```json
{
  "email": "student@etown.edu",
  "password": "mypassword123"
}
```
Must be called with an existing OAuth Bearer token. Links a local identity to the currently authenticated user.
 
---
 
### 👤 Users — `/api/users`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users` | Public | List all users (name, profileImageUrl) |
| GET | `/api/users/{id}` | Public | Get a specific user by ID |
| GET | `/api/users/me` | Authenticated | Get the current user's profile |
| POST | `/api/users/me` | Authenticated | Upsert user on first OAuth login — creates or links identity |
| PUT | `/api/users/me` | Authenticated | Update display name or profile image URL |
| DELETE | `/api/users/me` | Authenticated | Delete own account and profile image |
| POST | `/api/users/me/profile-image` | Authenticated | Upload a new profile photo (multipart/form-data, 5 MB max, JPEG/PNG/GIF/WEBP) |
| GET | `/api/users/me/identities` | Authenticated | List all linked login providers |
| POST | `/api/users/me/identities/primary/{id}` | Authenticated | Set a linked identity as the primary/display email |
| DELETE | `/api/users/me/identities/{id}` | Authenticated | Unlink a provider (at least one must remain) |
 
**PUT `/api/users/me`**
```json
{
  "name": "Jane Doe",
  "profileImageUrl": null
}
```
 
**POST `/api/users/me/profile-image`**
Send as `multipart/form-data` with a field named `file`.
 
---
 
### 📁 Projects — `/api/projects` and `/api/users/{userId}/projects`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/projects` | Public | List all projects across all users. Supports `?status=` and `?type=` |
| GET | `/api/projects/trending-topics` | Public | Top N most-used topic names. Supports `?limit=` (default 20) |
| GET | `/api/users/{userId}/projects` | Public | List projects for a specific user. Supports `?status=` and `?type=` |
| GET | `/api/users/{userId}/projects/{id}` | Public | Get a single project with topics, media, and collaborators |
| GET | `/api/users/{userId}/courses/{courseId}/projects` | Public | List projects scoped to a specific course enrollment |
| POST | `/api/users/{userId}/projects` | Owner only | Create a project |
| PUT | `/api/users/{userId}/projects/{id}` | Owner or Collaborator | Update project fields |
| DELETE | `/api/users/{userId}/projects/{id}` | Owner only | Delete a project |
 
**POST / PUT `/api/users/{userId}/projects`**
```json
{
  "title": "JayWiki",
  "description": "Campus portfolio system",
  "projectType": "academic",
  "status": "active",
  "courseId": 3,
  "startDate": "2026-01-15",
  "endDate": null,
  "githubUrl": "https://github.com/Etown-CS/JayWiki",
  "demoUrl": "https://ashy-tree-0238aca0f.4.azurestaticapps.net"
}
```
 
Valid `projectType` values: `academic` · `research` · `club` · `personal`  
Valid `status` values: `active` · `completed` · `archived`
 
---
 
### 🏷 Topics — `/api/projects/{projectId}/topics`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/projects/{projectId}/topics` | Public | List all topics for a project |
| GET | `/api/projects/{projectId}/topics/{id}` | Public | Get a single topic |
| POST | `/api/projects/{projectId}/topics` | Owner or Collaborator | Add a topic tag |
| PUT | `/api/projects/{projectId}/topics/{id}` | Owner or Collaborator | Update a topic name |
| DELETE | `/api/projects/{projectId}/topics/{id}` | Owner or Collaborator | Delete a topic |
 
**POST / PUT**
```json
{ "name": "Angular" }
```
Topic names must be unique per project.
 
---
 
### 👥 Project Collaborators — `/api/projects/{projectId}/collaborators`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/projects/{projectId}/collaborators` | Public | List all collaborators on a project |
| POST | `/api/projects/{projectId}/collaborators` | Owner only | Add a collaborator by email |
| DELETE | `/api/projects/{projectId}/collaborators/{userId}` | Owner only | Remove a collaborator |
 
**POST**
```json
{ "email": "teammate@etown.edu" }
```
The email must belong to a registered JayWiki user. Collaborator emails are normalized (trimmed + lowercased) before lookup.
 
---
 
### 🖼 Project Media — `/api/projects/{projectId}/media`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/projects/{projectId}/media` | Public | List all media attached to a project |
| POST | `/api/projects/{projectId}/media` | Owner or Collaborator | Add media (image, video, or link) |
| DELETE | `/api/projects/{projectId}/media/{id}` | Owner or Collaborator | Delete a media entry; blob is deleted best-effort |
 
**POST** — send as `multipart/form-data`:
 
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `MediaType` | string | Yes | `image` · `video` · `link` |
| `File` | file | For image/video | Max 10 MB (image) · 100 MB (video) |
| `Url` | string | For link | Full URL |
 
---
 
### 🎓 Course Catalog — `/api/courses`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/courses` | Public | List catalog entries. Supports `?department=` and `?search=` |
| GET | `/api/courses/{id}` | Public | Get a single catalog entry |
| GET | `/api/courses/{id}/enrollments` | Public | All students enrolled in this course with their projects |
| POST | `/api/courses` | Instructor/Admin | Add a course to the catalog |
| PUT | `/api/courses/{id}` | Instructor/Admin | Update a catalog entry |
| DELETE | `/api/courses/{id}` | Instructor/Admin | Delete a catalog entry (blocked if enrollments exist) |
 
**POST / PUT**
```json
{
  "courseCode": "CS461",
  "courseName": "Software Engineering Capstone",
  "department": "Computer Science",
  "credits": 3,
  "description": "Senior capstone project course."
}
```
Course codes are always stored uppercase and must be unique.
 
---
 
### 📋 Course Enrollments — `/api/users/{userId}/courses`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users/{userId}/courses` | Public | List a student's enrolled courses |
| GET | `/api/users/{userId}/courses/{id}` | Public | Get enrollment detail with linked projects |
| POST | `/api/users/{userId}/courses` | Owner or Instructor/Admin | Enroll in a course |
| PUT | `/api/users/{userId}/courses/{id}` | Owner or Instructor/Admin | Update semester, year, or instructor |
| DELETE | `/api/users/{userId}/courses/{id}` | Owner or Instructor/Admin | Remove an enrollment |
 
**POST**
```json
{
  "catalogId": 5,
  "semester": "Fall",
  "year": 2025,
  "instructor": "Dr. Jessica Wang"
}
```
Valid `semester` values: `Fall` · `Spring` · `Summer` · `Fall/Spring`  
Duplicate enrollments (same catalogId + semester + year) are rejected.
 
---
 
### 📅 Events — `/api/events`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/events` | Public | List all events. Supports `?category=` and `?search=` |
| GET | `/api/events/{id}` | Public | Get event detail with registrations, media, and awards |
| GET | `/api/users/{userId}/events` | Public | List all events a user is registered for |
| POST | `/api/events` | Instructor/Admin | Create a new event |
| PUT | `/api/events/{id}` | Instructor/Admin | Update an event |
| DELETE | `/api/events/{id}` | Instructor/Admin | Delete an event (cascades to registrations, media, and awards) |
 
**POST / PUT**
```json
{
  "title": "ECS Capstone Showcase",
  "description": "Annual presentation of senior capstone projects.",
  "category": "academic",
  "eventDate": "2026-04-25T13:00:00Z"
}
```
Valid `category` values: `academic` · `club` · `sport` · `other`
 
---
 
### ✅ Event Registrations — `/api/events/{eventId}/registrations`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/events/{eventId}/registrations` | Public | List all registrations for an event |
| POST | `/api/events/{eventId}/registrations` | Authenticated | Register the current user for an event |
| DELETE | `/api/events/{eventId}/registrations` | Authenticated | Unregister the current user from an event |
 
No request body required for POST or DELETE — the current user is resolved from the Bearer token.  
Returns `409 Conflict` if the user is already registered.
 
---
 
### 🎞 Event Media — `/api/events/{eventId}/media`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/events/{eventId}/media` | Public | List all media attached to an event |
| POST | `/api/events/{eventId}/media` | Authenticated | Add media (image, video, or link) |
| DELETE | `/api/events/{eventId}/media/{id}` | Authenticated | Delete a media entry; blob deleted best-effort |
 
**POST** — send as `multipart/form-data` with the same fields as [Project Media](#-project-media----apiprojectsprojectidmedia).
 
---
 
### 🏆 Awards
 
#### Event Awards — `/api/events/{eventId}/awards`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/events/{eventId}/awards` | Public | List all awards for an event |
| GET | `/api/events/{eventId}/awards/{id}` | Public | Get a single event award |
| POST | `/api/events/{eventId}/awards` | Instructor/Admin | Create an award for an event |
| PUT | `/api/events/{eventId}/awards/{id}` | Instructor/Admin | Update an event award |
| DELETE | `/api/events/{eventId}/awards/{id}` | Instructor/Admin | Delete an event award |
 
#### User Awards — `/api/users/{userId}/awards`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users/{userId}/awards` | Public | List all awards belonging to a user |
| POST | `/api/users/{userId}/awards` | Instructor/Admin | Create an award assigned to a user |
| DELETE | `/api/users/{userId}/awards/{id}` | Instructor/Admin | Delete a user award |
 
#### Award Detail — `/api/awards/{id}`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/awards/{id}` | Public | Get a single award with recipient and linked event |
 
**POST (both award types)**
```json
{
  "title": "Best Capstone Project",
  "description": "Awarded for outstanding senior capstone work.",
  "eventId": 2,
  "awardedAt": "2026-04-25T15:00:00Z"
}
```
`eventId` is optional for user awards. `awardedAt` defaults to the current UTC time if omitted.
 
---
 
### 🔗 Socials — `/api/users/{userId}/socials`
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users/{userId}/socials` | Public | List all social links for a user |
| GET | `/api/users/{userId}/socials/{id}` | Public | Get a single social link |
| POST | `/api/users/{userId}/socials` | Owner or Instructor/Admin | Add a social link |
| PUT | `/api/users/{userId}/socials/{id}` | Owner or Instructor/Admin | Update a social link |
| DELETE | `/api/users/{userId}/socials/{id}` | Owner or Instructor/Admin | Delete a social link |
 
**POST / PUT**
```json
{
  "platform": "github",
  "url": "https://github.com/mattsmith",
  "username": "mattsmith"
}
```
`platform` is stored lowercase. Common values: `github` · `linkedin` · `website` · `twitter` · `instagram`
 
---
 
## Common Response Codes
 
| Code | Meaning |
|------|---------|
| `200 OK` | Request succeeded |
| `201 Created` | Resource created successfully |
| `204 No Content` | Deletion succeeded |
| `400 Bad Request` | Validation error or missing required field |
| `401 Unauthorized` | Missing or invalid Bearer token |
| `403 Forbidden` | Authenticated but insufficient permissions |
| `404 Not Found` | Resource does not exist |
| `409 Conflict` | Duplicate resource (unique constraint violation) |
 