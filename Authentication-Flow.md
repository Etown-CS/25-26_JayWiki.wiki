JayWiki supports three authentication providers — Google OAuth 2.0, Microsoft Entra ID, and local email/password. All three share a single user identity model on the backend, and a policy-based multi-scheme JWT selector routes each incoming token to the correct validation scheme by inspecting the `iss` claim.
 
> 📄 **Full document:** [`Docs/oauthauthenticationflow.md`](https://github.com/Etown-CS/JayWiki/blob/main/Docs/oauthauthenticationflow.md)
 
---
 
## OAuth Flow (Google or Microsoft)
 
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend as Angular Frontend<br/>(angular-oauth2-oidc)
    participant Provider as Google OAuth 2.0<br/>or Microsoft Entra ID
    participant Backend as ASP.NET Core API
    participant DB as Azure SQL Database
 
    User->>Frontend: Click "Sign in with Google" or "Sign in with Microsoft"
 
    Frontend->>Provider: Redirect with client_id, redirect_uri, scopes, PKCE
    Provider->>User: Present login page
    User->>Provider: Enter credentials & consent
    Provider->>Frontend: Redirect with authorization code
    Frontend->>Provider: Exchange code for token
    Provider-->>Frontend: ID token (Google) or Access token (Microsoft)
 
    Note over Frontend: Token + provider stored in localStorage / sessionStorage
 
    Frontend->>Backend: POST /api/users/me (Authorization: Bearer token)
    Backend->>Backend: Inspect 'iss' claim → route to correct JWT scheme
    Backend->>Provider: Validate signature + expiry using provider public keys
    Provider-->>Backend: Token valid ✓
 
    Backend->>DB: SELECT FROM UserIdentities WHERE Provider = ? AND ProviderEmail = ?
 
    alt Returning user
        DB-->>Backend: Identity + user found
        Backend->>Frontend: 200 OK — user profile
    else Same email, different provider
        DB-->>Backend: No identity for this provider — email exists under another
        Backend->>DB: INSERT INTO UserIdentities (link to existing user)
        Backend->>Frontend: 200 OK — user profile
    else First-time login
        DB-->>Backend: No identity or user found
        Backend->>DB: INSERT INTO Users + UserIdentities
        Backend->>Frontend: 201 Created — new user profile
    end
 
    Frontend->>User: Navigate to dashboard
```
 
---
 
## Local Email/Password Flow
 
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend as Angular Frontend
    participant Backend as ASP.NET Core API
    participant DB as Azure SQL Database
 
    Note over User,DB: Registration
    User->>Frontend: Enter email, password, name
    Frontend->>Backend: POST /api/auth/register
    Backend->>DB: INSERT INTO Users + UserIdentities (BCrypt hash, IsPrimary=true)
    Backend->>Frontend: Return JWT + user info
    Frontend->>Frontend: Store token as 'local_token' in localStorage
 
    Note over User,DB: Login
    User->>Frontend: Enter email + password
    Frontend->>Backend: POST /api/auth/login
    Backend->>DB: SELECT FROM UserIdentities WHERE Provider='local'
    Backend->>Backend: BCrypt.Verify (static dummy hash prevents timing attacks)
    alt Valid credentials
        Backend->>Frontend: Return JWT + user info
        Frontend->>User: Navigate to dashboard
    else Invalid credentials
        Backend->>Frontend: 401 Unauthorized
    end
```
 
---
 
## Token Validation Detail
 
```mermaid
flowchart TD
    Start([Incoming API Request]) --> HasToken{Bearer token present?}
    HasToken -->|No| E401A[401 Unauthorized]
    HasToken -->|Yes| ReadIss[Read 'iss' claim]
 
    ReadIss --> RouteScheme{Which issuer?}
    RouteScheme -->|accounts.google.com| Google[Google scheme<br/>Validate ID token against clientId]
    RouteScheme -->|login.microsoftonline.com| Microsoft[Microsoft scheme<br/>Validate access token<br/>skipIssuerCheck: true]
    RouteScheme -->|jaywiki-api| Local[Local scheme<br/>Validate HMAC-SHA256 signature]
    RouteScheme -->|Unknown| E401B[401 Unauthorized<br/>Rejected before DB access]
 
    Google --> SigCheck{Signature + expiry valid?}
    Microsoft --> SigCheck
    Local --> SigCheck
 
    SigCheck -->|No| E401C[401 Unauthorized]
    SigCheck -->|Yes| DBLookup[SELECT FROM UserIdentities<br/>WHERE Provider = ? AND ProviderEmail = ?]
 
    DBLookup -->|Found| Authorized[✅ Request authorized]
    DBLookup -->|Not found| E404[404 / 401]
 
    style E401A fill:#FF6B6B,color:#fff
    style E401B fill:#FF6B6B,color:#fff
    style E401C fill:#FF6B6B,color:#fff
    style E404 fill:#FFA500,color:#fff
    style Authorized fill:#50C878,color:#fff
```
 
---
 
## Key Implementation Notes
 
| Detail | Value |
|--------|-------|
| Google token type sent to backend | ID token |
| Microsoft token type sent to backend | Access token |
| Local token storage key | `localStorage` → `local_token` |
| Provider tracked via | `sessionStorage` → `auth_provider` |
| `skipIssuerCheck` required for Microsoft | Yes — common endpoint tokens have tenant-specific issuers |
| Local JWT expiry | 7 days |
| Google / Microsoft token expiry | 1 hour (auto-refreshed by library) |
| User lookup always scoped by | Both `Provider` AND `ProviderEmail` — never email alone |
 