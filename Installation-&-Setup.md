This guide will help you get JayWiki running on your local machine.
 
> 📄 **Looking for the full setup guide?** The repository includes a comprehensive step-by-step setup document covering Azure resource creation, GitHub Actions configuration, OAuth app registration, and more — see [`Docs/projectsetup.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/projectsetup.md).
 
---
 
## Prerequisites
 
Make sure you have the following installed:
 
- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [.NET SDK 10.0](https://dotnet.microsoft.com/download)
- [Angular CLI](https://angular.dev/tools/cli) 17+
```bash
# Verify installations
node --version       # v18.x.x or higher
dotnet --version     # 10.0.x
ng version           # Angular CLI 17.x.x or higher
```
 
You will also need accounts for:
 
- [Microsoft Azure](https://portal.azure.com/) – App Service, SQL Database, Blob Storage, Static Web Apps
- [Google Cloud Console](https://console.cloud.google.com/) – Google OAuth 2.0 client credentials
- [Microsoft Entra ID](https://portal.azure.com/) – App registration for Microsoft OAuth
Optional but recommended:
 
- [Azure Data Studio](https://azure.microsoft.com/en-us/products/data-studio) or [SSMS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) for inspecting the database
- [Postman](https://www.postman.com/) for testing backend endpoints (Swashbuckle v10 has a known breaking change — see [Lessons Learned](https://github.com/Etown-CS/JayWiki/wiki/Lessons-Learned))
---
 
## Step 1: Clone the Repository
 
```bash
git clone https://github.com/Etown-CS/JayWiki.git
cd JayWiki
```
 
---
 
## Step 2: Configure the Backend
 
### Create your `.env` file
 
Copy the example environment file into the project root:
 
```bash
cp .env.example .env
```
 
Open `.env` and fill in your values:
 
```env
# Database
ConnectionStrings__DefaultConnection=Server=tcp:your-server.database.windows.net,1433;Initial Catalog=your-db;...
 
# Azure Blob Storage
AZURE_BLOB_CONNECTION_STRING=DefaultEndpointsProtocol=https;AccountName=...
 
# Google OAuth
Authentication__Google__ClientId=your-google-client-id
GOOGLE_CLIENT_ID=your-google-client-id
 
# Microsoft OAuth
Authentication__Microsoft__ClientId=your-microsoft-client-id
MICROSOFT_CLIENT_ID=your-microsoft-client-id
MICROSOFT_TENANT_ID=common
MICROSOFT_API_SCOPE=openid profile email
 
# JWT (local auth)
JWT_SIGNING_KEY=your-random-32-char-minimum-key
 
# API base URL (for frontend set-env.mjs)
NG_API_BASE_URL=http://localhost:5227
 
# CORS
Cors__AllowedOrigins__0=http://localhost:4200
```
 
> **⚠️ Important:** Environment variables use `__` (double underscore) as the separator and always override `appsettings.json`. If a value is not loading, check `.env` first.
 
> **⚠️ Important:** The `.env` file is gitignored and should never be committed to version control.
 
### Generating a JWT signing key
 
The `JWT_SIGNING_KEY` must be at least 32 characters. You can generate one in PowerShell:
 
```powershell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```
 
Or in your terminal:
 
```bash
openssl rand -base64 32
```
 
---
 
## Step 3: Set Up the Database
 
### Run EF Core migrations
 
From the `Backend` directory:
 
```bash
cd Backend
dotnet restore
dotnet ef database update
```
 
This will apply all migrations to your Azure SQL Database (or a local SQL Server instance if you have one configured).
 
> **Note:** If you are connecting to Azure SQL, make sure your local IP address is added to the SQL Server firewall rules in the Azure Portal before running migrations.
 
---
 
## Step 4: Run the Backend
 
```bash
dotnet run
```
 
The API will be available at **http://localhost:5227**.
 
To verify it is running, open **http://localhost:5227/swagger** in your browser. You should see the Swagger UI with all available endpoints.
 
> **⚠️ Note:** Swashbuckle v10 ships with a breaking change in `Microsoft.OpenApi v2.0`. If Swagger fails to load, use Postman for API testing instead. See [Lessons Learned](https://github.com/Etown-CS/JayWiki/wiki/Lessons-Learned) for details.
 
---
 
## Step 5: Set Up the Frontend
 
Open a new terminal window and navigate to the `frontend` directory:
 
```bash
cd frontend
npm install
```
 
The `npm start` script automatically runs `set-env.mjs` before `ng serve`, which reads your `.env` file and generates the Angular environment files:
 
```bash
npm start
```
 
The app will be available at **http://localhost:4200**.
 
> **⚠️ Note:** Tailwind CSS v4 is incompatible with Angular 17. The project is pinned to `tailwindcss@3.4.1`. Do not upgrade Tailwind without first upgrading Angular to v18+.
 
---
 
## Step 6: Configure OAuth
 
### Google OAuth
 
1. Go to [Google Cloud Console](https://console.cloud.google.com/) → **APIs & Services** → **Credentials**
2. Create an **OAuth 2.0 Client ID** (Web application)
3. Add the following to **Authorized JavaScript origins**: `http://localhost:4200`
4. Add the following to **Authorized redirect URIs**: `http://localhost:4200/index.html`
5. Copy the **Client ID** into your `.env` file as `GOOGLE_CLIENT_ID` and `Authentication__Google__ClientId`
### Microsoft OAuth
 
1. Go to [Azure Portal](https://portal.azure.com/) → **App registrations** → **New registration**
2. Set supported account types to **Accounts in any organizational directory AND personal Microsoft accounts**
3. Add a **Single-page application (SPA)** redirect URI: `http://localhost:4200/index.html`
4. Copy the **Application (client) ID** into your `.env` file as `MICROSOFT_CLIENT_ID` and `Authentication__Microsoft__ClientId`
> **Note:** Use the `common` endpoint to support both @etown.edu organizational accounts and personal Microsoft accounts. `skipIssuerCheck: true` is required in the frontend config and `ValidateIssuer: false` is required in the backend — tokens from the common endpoint carry tenant-specific issuers that will never match the common issuer URL. Security is maintained via cryptographic signature and audience validation.
 
---
 
## Step 7: Verify Everything Is Working
 
| Check | Expected Result |
|-------|----------------|
| `dotnet run` in `/Backend` | API starts, no errors in terminal |
| `http://localhost:5227/swagger` | Swagger UI loads with all endpoints |
| `npm start` in `/frontend` | Angular app compiles without errors |
| `http://localhost:4200` | App loads in browser |
| Google sign-in | Redirects back to app, user row created in DB |
| Microsoft sign-in | Redirects back to app, user row created in DB |
| Local register | Returns JWT, navigates to dashboard |
| `GET /api/users/me` | Returns correct user profile for each provider |
 
---
 
## Troubleshooting
 
> 📄 **Encountered something unexpected?** The repository includes a full record of non-obvious gotchas, configuration surprises, and hard-won fixes from development — see [`Docs/LESSONS_LEARNED.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/LESSONS_LEARNED.md).
 
**Cannot connect to Azure SQL Database**
- Add your local IP to the SQL Server firewall in the Azure Portal
- Verify the connection string in `.env` is correct (no unescaped special characters in the password)
**CORS errors in the browser**
- Check that `Cors__AllowedOrigins__0` in `.env` is set to `http://localhost:4200`, not the backend URL
- Confirm `app.UseCors()` appears before `app.UseAuthentication()` in `Program.cs`
- Restart the backend after any config changes
**OAuth not working**
- Verify redirect URIs match exactly in the Google/Microsoft consoles (including the `/index.html` suffix)
- For Microsoft: confirm the redirect URI type is **Single-page application (SPA)**, not **Web**
- Clear browser cache and localStorage between attempts
**`set-env.mjs` fails with "NG_API_BASE_URL is not set"**
- Ensure your `.env` file exists in the project root (one level above `frontend/`)
- Confirm `NG_API_BASE_URL` is present and not empty
**Frontend shows blank page after deployment**
- Angular 17+ outputs to `dist/frontend/browser`, not `dist/frontend`
- Check that `output_location` in your Static Web Apps workflow is set to `dist/frontend/browser`
 