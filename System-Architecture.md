JayWiki is a three-tier cloud application deployed entirely on Microsoft Azure. The frontend, backend, and data layer are each hosted as separate managed services.
 
> 📄 **Full document:** [`Docs/systemarchitecture.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/systemarchitecture.md)
 
---
 
## Architecture Diagram
 
```mermaid
flowchart TB
    subgraph User["User Layer"]
        Browser["Web Browser<br/>(Desktop/Mobile)"]
    end
 
    subgraph GitHub["CI/CD Pipeline"]
        GH["GitHub Repository<br/>(Git Version Control)"]
        Actions["GitHub Actions<br/>(Automated Deployment)"]
    end
 
    subgraph Azure["Microsoft Azure Cloud Infrastructure"]
        subgraph Presentation["Presentation Tier"]
            SWA["Azure Static Web Apps<br/>Angular SPA<br/>(TypeScript + Tailwind CSS)"]
        end
 
        subgraph Application["Application Tier"]
            AppService["Azure App Service<br/>ASP.NET Core Web API<br/>(.NET 10 + Entity Framework Core 10)<br/>Local auth issued here (email/password JWT)"]
        end
 
        subgraph Data["Data Tier"]
            SQL["Azure SQL Database<br/>Relational Data Storage<br/>(Users, Projects, Courses, Events)"]
            Blob["Azure Blob Storage<br/>Multimedia Content<br/>(Profile Images, Media)"]
        end
    end
 
    subgraph Auth["External Authentication Providers"]
        Google["Google OAuth 2.0<br/>(Personal Google accounts)"]
        Microsoft["Microsoft Entra ID<br/>(common endpoint)<br/>(@etown.edu + personal Microsoft accounts)"]
    end
 
    Browser -->|"HTTPS"| SWA
    Browser -.->|"OAuth Login"| Google
    Browser -.->|"OAuth Login"| Microsoft
 
    SWA -->|"REST API<br/>(HTTPS + JWT)"| AppService
 
    AppService -->|"SQL Queries<br/>(Entity Framework)"| SQL
    AppService -->|"Media Upload/Retrieval"| Blob
 
    AppService -.->|"Token Validation"| Google
    AppService -.->|"Token Validation"| Microsoft
 
    GH --> Actions
    Actions -.->|"Deploy Frontend"| SWA
    Actions -.->|"Deploy Backend<br/>+ EF Migrations"| AppService
 
    classDef azureService fill:#0078D4,stroke:#004578,stroke-width:2px,color:#fff
    classDef userLayer fill:#50C878,stroke:#2E8B57,stroke-width:2px,color:#fff
    classDef authLayer fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
    classDef cicdLayer fill:#FFA500,stroke:#CC8400,stroke-width:2px,color:#fff
 
    class SWA,AppService,SQL,Blob azureService
    class Browser userLayer
    class Google,Microsoft authLayer
    class GH,Actions cicdLayer
```
 
---
 
## Tier Summary
 
**Presentation Tier — Azure Static Web Apps**
Hosts the compiled Angular SPA. Served from a global CDN with free SSL. All unknown routes fall back to `index.html` for client-side routing.
 
**Application Tier — Azure App Service (B1)**
Hosts the ASP.NET Core Web API. Also acts as the local auth issuer — generates and validates its own signed JWTs for email/password accounts. B1 tier eliminates the cold starts present on the free F1 tier.
 
**Data Tier — Azure SQL Database + Azure Blob Storage**
Azure SQL stores all relational data via Entity Framework Core. Azure Blob Storage holds profile images and project/event media with public read access so URLs can be used directly in `<img>` tags.
 
**External Authentication Providers**
Google OAuth 2.0 and Microsoft Entra ID (common endpoint) handle OAuth flows. Token validation happens on the backend using a policy-based multi-scheme JWT selector — see [Authentication Flow](https://github.com/Etown-CS/JayWiki/wiki/Authentication-Flow) for details.
 
**CI/CD Pipeline — GitHub Actions**
Two workflows run on every push to `main` — one deploys the frontend to Azure Static Web Apps, the other builds and deploys the backend to Azure App Service.
 
---
 
## Authentication Providers Summary
 
| Provider | Type | Token Sent to Backend |
|----------|------|-----------------------|
| Google OAuth 2.0 | External | ID token |
| Microsoft Entra ID (common endpoint) | External | Access token |
| Local (email/password) | Internal — backend-issued | Backend JWT |
 