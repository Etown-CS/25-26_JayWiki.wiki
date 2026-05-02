This page documents every external service account, resource, and credential used by JayWiki. It is intended as a handoff reference for department maintainers and future developers.
 
> **⚠️ Security Note:** This page documents account locations and access points only — no secrets, passwords, or API keys are stored here. All sensitive values live in `.env` locally and in Azure App Service Application Settings in production.
 
---
 
## Microsoft Azure
 
**Account:** Personal Microsoft account — `etownjaywiki@outlook.com`
 
> The Microsoft Entra ID app registration is under this personal account rather than the school tenant because school IT does not grant students tenant-level admin permissions required for app registrations. This account supports both `@etown.edu` organizational logins and personal Microsoft accounts via the common endpoint.
 
**Subscription:** Azure for Students (~$100 credit)  
**Resource Group:** `jaywiki-rg` (East US — metadata only)  
**Portal:** [portal.azure.com](https://portal.azure.com)
 
---
 
### Azure Resources
 
| Resource | Name | Type | Region |
|----------|------|------|--------|
| Resource Group | `jaywiki-rg` | Resource group | East US |
| App Service | `jaywiki-api-ms` | App Service (B1, Linux) | East US |
| App Service Plan | `ASP-jaywikirg-b642` | App Service plan | East US |
| Application Insights | `jaywiki-api-ms` | Application Insights | East US |
| Static Web App | `jaywiki-frontend` | Static Web App (Free) | East US 2 |
| SQL Server | `jaywiki-server-ms` | SQL server | West US 2 |
| SQL Database | `jaywiki-db` | SQL database (Basic 5 DTUs) | West US 2 |
| Storage Account | `jaywikims` | Storage account | *(region set on account)* |
 
> **⚠️ Performance Note:** The App Service (East US) and SQL Database (West US 2) are in different regions, adding ~60–80ms cross-region latency per database query. This is acceptable for development — co-locate all resources in a single region before scaling to production.
 
---
 
### Azure App Service — `jaywiki-api-ms`
 
Hosts the ASP.NET Core backend API.
 
- **URL:** `https://jaywiki-api-ms.azurewebsites.net`
- **Tier:** Basic B1 (no cold starts)
- **Runtime:** .NET 10, Linux
- **Deployment:** Automatic via GitHub Actions on push to `main`
**Application Settings** (set under Configuration → Application settings in the Azure Portal):
 
| Key | Description |
|-----|-------------|
| `ConnectionStrings__DefaultConnection` | Azure SQL connection string |
| `Authentication__Google__ClientId` | Google OAuth client ID |
| `Authentication__Microsoft__ClientId` | Microsoft Entra ID client ID |
| `JWT_SIGNING_KEY` | HMAC-SHA256 signing key for local auth JWTs |
| `AZURE_BLOB_CONNECTION_STRING` | Azure Blob Storage connection string |
| `Cors__AllowedOrigins__0` | Production frontend URL |
 
> These settings override `appsettings.json` at runtime. Never store secrets directly in `appsettings.json`.
 
---
 
### Azure Static Web Apps — `jaywiki-frontend`
 
Hosts the compiled Angular frontend.
 
- **URL:** `https://ashy-tree-0238aca0f.4.azurestaticapps.net`
- **Tier:** Free
- **Deployment:** Automatic via GitHub Actions on push to `main`
- **SPA Routing:** Configured in `frontend/public/staticwebapp.config.json` — all routes fall back to `index.html`
**Environment variables** (injected at build time via GitHub Actions secrets):
 
| Secret | Description |
|--------|-------------|
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `MICROSOFT_CLIENT_ID` | Microsoft Entra ID client ID |
| `MICROSOFT_TENANT_ID` | `common` (supports org + personal accounts) |
| `MICROSOFT_API_SCOPE` | OAuth scopes (`openid profile email`) |
| `NG_API_BASE_URL` | Production backend URL |
 
---
 
### Azure SQL Database — `jaywiki-db`
 
Stores all relational data — users, identities, projects, courses, events, and media metadata.
 
- **Server:** `jaywiki-server-ms.database.windows.net`
- **Database:** `jaywiki-db`
- **Tier:** Basic (5 DTUs, 2 GB)
- **ORM:** Entity Framework Core 10 (code-first migrations)
To connect locally, add your IP to the SQL Server firewall rules:  
Azure Portal → `jaywiki-server-ms` → **Networking** → **Add client IP** → Save.
 
---
 
### Azure Blob Storage — `jaywikims`
 
Stores profile images and project/event media files.
 
- **Containers:**
| Container | Access | Used For |
|-----------|--------|----------|
| `profile-images` | Blob (public read) | User profile photos |
| `project-media` | Blob (public read) | Project images and videos |
| `event-media` | Blob (public read) | Event images and videos |
 
> Public blob access is required so that uploaded image URLs can be used directly in `<img>` tags without expiring signed URLs.
 
---
 
## Google Cloud Console
 
**Account:** `etownjaywiki@gmail.com`  
**Project:** JayWiki  
**Console:** [console.cloud.google.com](https://console.cloud.google.com)
 
### OAuth 2.0 Client — `JayWiki SPA Client`
 
- **Type:** Web application
- **Client ID:** `971736818804-5cvn...` *(full ID stored in `.env` and Azure App Settings)*
- **Created:** March 24, 2026
**Authorized JavaScript Origins:**
 
| Environment | Origin |
|-------------|--------|
| Local | `http://localhost:4200` |
| Production | `https://ashy-tree-0238aca0f.4.azurestaticapps.net` |
 
**Authorized Redirect URIs:**
 
| Environment | URI |
|-------------|-----|
| Local | `http://localhost:4200/index.html` |
| Production | `https://ashy-tree-0238aca0f.4.azurestaticapps.net/index.html` |
 
> **Note:** `angular-oauth2-oidc` requires a `dummyClientSecret` field even for SPA flows where no secret exists. This is a library quirk — the value is never sent to Google and poses no security risk. Google's security relies on redirect URI validation and PKCE.
 
---
 
## Microsoft Entra ID
 
**Account:** Personal Microsoft account — `etownjaywiki@outlook.com`  
**Portal:** [portal.azure.com](https://portal.azure.com) → App registrations  
 
### App Registration — `JayWiki`
 
- **Application (client) ID:** `82270dd5-280c-4a0d-87ad-085982822ff1`
- **Created:** March 22, 2026
- **Supported account types:** Accounts in any organizational directory AND personal Microsoft accounts
- **Endpoint:** `https://login.microsoftonline.com/common/v2.0` (common endpoint)
**Redirect URIs (Single-page application):**
 
| Environment | URI |
|-------------|-----|
| Local | `http://localhost:4200/index.html` |
| Production | `https://ashy-tree-0238aca0f.4.azurestaticapps.net/index.html` |
 
> **Important:** Redirect URIs must be registered as type **Single-page application (SPA)** — not **Web**. Using the wrong type will cause the OAuth flow to fail silently.
 
> **Important:** `skipIssuerCheck: true` must be set in the frontend `AuthConfig` and `ValidateIssuer: false` must be set in the backend JWT Bearer scheme for Microsoft. Tokens issued via the common endpoint carry tenant-specific issuers that will never match the common issuer URL. Security is maintained via cryptographic signature and audience validation.
 
---
 
## GitHub
 
**Organization:** [Etown-CS](https://github.com/Etown-CS)  
**Repository:** [Etown-CS/JayWiki](https://github.com/Etown-CS/JayWiki)
 
### GitHub Actions Secrets
 
The following secrets must be configured under **Settings → Secrets and variables → Actions** for the CI/CD workflows to function:
 
| Secret | Used By | Description |
|--------|---------|-------------|
| `AZURE_STATIC_WEB_APPS_API_TOKEN_ASHY_TREE_0238ACA0F` | Frontend workflow | Deployment token for Azure Static Web Apps |
| `AZUREAPPSERVICE_PUBLISHPROFILE_D903FFF047374243809B4F413366A0D5` | Backend workflow | Publish profile for Azure App Service |
| `GOOGLE_CLIENT_ID` | Frontend workflow | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Frontend workflow | Google OAuth dummy client secret |
| `MICROSOFT_CLIENT_ID` | Frontend workflow | Microsoft Entra ID client ID |
| `MICROSOFT_TENANT_ID` | Frontend workflow | `common` |
| `MICROSOFT_API_SCOPE` | Frontend workflow | OAuth scopes |
| `NG_API_BASE_URL` | Frontend workflow | Production backend URL |
 
> To rotate any of these, update the value both in GitHub Secrets and in Azure App Service Application Settings (for backend secrets).
 