---
name: dotnet-breaking-changes
description: Known .NET upgrade breaking changes and fixes. Use during upgrade scan, fix and review.
---

# .NET breaking changes

Also check Microsoft's official lists; this file is not complete.
Apply only the entries for versions crossed, from above the current version up to the target.

## 7: SQL Server encryption
Symptom: database connection fails on certificate validation
Cause: connections are encrypted by default
Fix: install a trusted certificate; do not disable encryption or validation

## 7: Database triggers
Symptom: EF Core save fails on a SQL Server table with a trigger
Fix: declare it in OnModelCreating

```csharp
modelBuilder.Entity<Order>()
    .ToTable(t => t.HasTrigger("trg_Order"));
```

## 7: Default authentication scheme
Symptom: authentication behaves differently when only one scheme is registered
Fix: check protected and anonymous endpoints; set the intended defaults explicitly

## 7: Controller service binding
Symptom: parameter is now resolved from dependency injection instead of the request
Fix: mark its source explicitly, for example `[FromBody]`

## 8: Container port
Symptom: load balancer health check fails
Cause: the default container port changed from 80 to 8080
Fix: update the container and target group ports, or set `ASPNETCORE_HTTP_PORTS=80` if the container user is allowed to use that port

## 8: EF Core Contains query
Symptom: SQL syntax error on older SQL Server compatibility levels
Fix: configure the provider's compatibility level to match the database

## 9: Pending model changes
Symptom: applying migrations throws an error
Fix: review the difference and prepare the missing migration for approval; do not just suppress the warning

## Adding an entry
Add only verified fixes, with version, symptom, cause, fix and the repository where found. Never include secrets or real data. The owner approves changes to this file.
