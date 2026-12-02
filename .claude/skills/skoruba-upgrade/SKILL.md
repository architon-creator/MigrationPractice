---
name: skoruba-upgrade
description: Assess and upgrade a Skoruba IdentityServer Admin solution (Duende or IdentityServer4). Use for any .NET upgrade of the Identity repository.
---

# Skoruba identity upgrade

## 1. Identify what is installed
- Record all `Skoruba.*`, `Duende.*` and `IdentityServer4*` package versions.
- Note whether the code uses Skoruba NuGet packages or copied source.
- List customizations: login pages, themes, Admin UI changes, claims, grant types, external providers, stores.
- Record the database provider and every DbContext with its migrations.

## 2. Choose the path
Version notes checked in December 2026. Confirm them against the official Skoruba releases before use.

| Skoruba Duende Admin | .NET | Duende IdentityServer |
|---|---|---|
| 1.1.0 | 6 | 6 |
| 1.2.0 | 6 | 6.2.1 |
| 2.0.0 | 8 | 7 |
| 2.6.0 | 9 | 7.2.1 |
| 3.0.0 | 10 | 7.4.7 |
| 3.3.1 | 10 | 8.0.11 |

- No .NET 7 Skoruba release was found. For target 7, try keeping current packages on `net7.0`. If EF Core 7 conflicts, report options, including keeping EF Core 6 packages.
- `Skoruba.IdentityServer4.*` is a different product line. Do not swap it for Duende packages without an approved plan.
- Version 3.0.0 replaced the Admin UI with a React and TypeScript one, so UI customizations need a separate plan.
- For later targets, read the upgrade notes of every release in between.
- Report Duende license requirements. The owner confirms the license.

## 3. Database
- Generate migration scripts for each DbContext for review. Do not apply them.
- Flag data loss, new tables, long locks and rollback limits.
- Require a verified backup before anyone applies a script.

## 4. Do not change without approval
Signing keys, data protection keys and application name, issuer URI, clients, secrets, scopes, redirect URIs, token lifetimes, cookie settings.

## 5. Identity checks (compare with baseline)
- `/.well-known/openid-configuration` and the signing key endpoint it lists
- Login, logout and failed login
- Authorization code with PKCE, client credentials and refresh token, as used
- Token claims, audience, issuer and lifetime
- Tokens and refresh tokens issued before the upgrade still work
- External providers, two-factor authentication and password reset, as used
- Admin UI and Admin API access control
- Each dependent app can sign in and call its APIs

Never copy tokens, keys or secrets into reports.
