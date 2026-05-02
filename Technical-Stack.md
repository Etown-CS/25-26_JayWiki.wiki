> 📄 **Looking for more details on the tech stack?** The repository includes a comprehensive document covering the tech stack in the view of the project as a whole — see [`Docs/techstack.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/techstack.md).

## Frontend
 
![Angular](https://img.shields.io/badge/Angular-17+-DD0031?style=for-the-badge&logo=angular&logoColor=white) – Component-based SPA framework; standalone components throughout
 
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) – Primary language for all frontend code; strict mode enabled
 
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.1-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) – Utility-first styling; pinned to v3.4.1 (v4 is incompatible with Angular 17)
 
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white) – Reactive data streams; `forkJoin` and `firstValueFrom` used throughout
 
![angular-oauth2-oidc](https://img.shields.io/badge/angular--oauth2--oidc-20.0-DD0031?style=for-the-badge) – Lightweight OAuth 2.0 / OIDC library for Google and Microsoft PKCE code flows
 
---
 
## Backend
 
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) – REST API framework; controllers, middleware, and policy-based auth
 
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white) – Primary language for all backend code
 
![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-10.0.5-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) – ORM for SQL Server; code-first migrations
 
![BCrypt.Net-Next](https://img.shields.io/badge/BCrypt.Net--Next-4.1-512BD4?style=for-the-badge) – Password hashing for local email/password accounts
 
![DotNetEnv](https://img.shields.io/badge/DotNetEnv-3.1-512BD4?style=for-the-badge) – `.env` file loading for local development secrets
 
---
 
## Database
 
![Azure SQL](https://img.shields.io/badge/Azure_SQL_Database-Basic_5_DTUs-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Cloud-hosted SQL Server; stores users, identities, projects, courses, events, and media metadata
 
---
 
## Authentication
 
![Google OAuth](https://img.shields.io/badge/Google_OAuth_2.0-4285F4?style=for-the-badge&logo=google&logoColor=white) – Personal Google accounts; ID token validated against client ID on the backend
 
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Common endpoint supporting both @etown.edu organizational and personal Microsoft accounts
 
![JWT](https://img.shields.io/badge/JWT-Local_Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) – Backend-issued HMAC-SHA256 tokens for email/password accounts; 7-day expiry
 
All three providers share a single policy-based multi-scheme JWT selector on the backend that routes token validation by inspecting the `iss` claim.
 
---
 
## File Storage
 
![Azure Blob Storage](https://img.shields.io/badge/Azure_Blob_Storage-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Profile images, project media, and event media; public blob access with permanent URLs
 
---
 
## Cloud Hosting
 
![Azure Static Web Apps](https://img.shields.io/badge/Azure_Static_Web_Apps-Free-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Hosts the Angular frontend with global CDN and free SSL
 
![Azure App Service](https://img.shields.io/badge/Azure_App_Service-B1_Basic-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Hosts the ASP.NET Core backend; B1 tier eliminates cold starts present on the free F1 tier
 
---
 
## DevOps
 
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) – CI/CD pipelines for automatic frontend and backend deployment on every push to `main`
 
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) – Version control, project board (47 issues across 8 milestones), and issue tracking
 
---
 
## Development Tools
 
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) – Primary editor with Angular Language Service and C# extensions
 
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) – API testing (used in place of Swagger due to a Swashbuckle v10 breaking change)
 
![Azure Portal](https://img.shields.io/badge/Azure_Portal-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) – Resource management, firewall configuration, and App Service settings
 
---
 
## AI Tools
 
The following AI tools were used during development for code suggestions, debugging assistance, and documentation. All final decisions and implementations were made by the developer.
 
![Claude](https://img.shields.io/badge/Claude-Anthropic-C8102E?style=for-the-badge) – Code suggestions, debugging, and documentation
 
![Copilot](https://img.shields.io/badge/Microsoft_Copilot-0078D4?style=for-the-badge&logo=microsoft&logoColor=white) – In-editor code completions
 
---
 
## Stack at a Glance
 
```
Frontend:   Angular 17+ · TypeScript · Tailwind CSS v3.4.1 · angular-oauth2-oidc · RxJS
Backend:    ASP.NET Core Web API (.NET 10) · Entity Framework Core 10.0.5 · BCrypt
Database:   Azure SQL Database (Basic 5 DTUs)
Auth:       Google OAuth 2.0 · Microsoft Entra ID (common endpoint) · Local JWT
Storage:    Azure Blob Storage
Hosting:    Azure App Service (B1) · Azure Static Web Apps
DevOps:     GitHub · GitHub Actions
```
 
**Estimated Monthly Cost:** ~$18.50/month — within the $100 Azure for Students credit
 
| Service | Cost |
|---------|------|
| Azure App Service B1 | ~$13/month |
| Azure SQL Database Basic | ~$5/month |
| Azure Blob Storage | ~$0.50/month |
| Azure Static Web Apps | Free |
| OAuth (all providers) | Free |
 