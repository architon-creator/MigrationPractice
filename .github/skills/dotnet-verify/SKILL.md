---
name: dotnet-verify
description: Verify a .NET repository at build time, run time and application level. Use for upgrade baselines, post-upgrade checks and package vulnerability checks.
---

# .NET verification

Use `build_command`, `test_command`, `solution_file` and `coverage_command` from `.github/migration-config.yml`.

## Rules
- Run the steps in order. Move on only when the current step passes. Mark later steps `not run`.
- In a baseline, record failures and do not fix them.
- After an upgrade, fix only failures caused by the upgrade. Stop after two failed attempts at the same step.
- Never delete, skip or weaken tests. Never report a check you did not run.
- Use non-production settings and test data only. Never print secrets or tokens.

## 1. Build time
1. `dotnet --info` and record the SDK used.
2. `dotnet restore <solution_file>` using only the approved NuGet sources.
3. Run `build_command`. Record errors and warning count.
4. Check that test settings do not point to production or shared data. If unsure, ask. Then run `test_command`. Record test names, total, passed, failed and skipped.
5. Run `coverage_command` unless it is `none`.
6. Run each command and record results by severity:
   - `dotnet list <solution_file> package --vulnerable --include-transitive`
   - `dotnet list <solution_file> package --deprecated`
7. If Dockerfiles exist, build the images. Do not push them.

## 2. Run time
1. Confirm the settings point to non-production resources. If unsure, ask before starting.
2. Check that startup will not apply database migrations or seed data. If it will, ask first.
3. Start the app with `dotnet run --project <project>`.
4. Check logs for startup, configuration, dependency injection, certificate and database errors.
5. Call the health endpoints and confirm the listening port.
6. Stop the processes you started.

## 3. Application
1. Use `key_flows` from the config, or flows the owner confirmed, each with an expected result. If none exist, suggest some and ask.
2. Run the flows you can automate. List the others as manual tests with steps.
3. Test failure cases too, such as access without a token.
4. Use only the payment sandbox for payments.

## Report
| Step | Check | Baseline | Current | Result | Evidence |
|---|---|---|---|---|---|

Result is `pass`, `fail` or `not run`. Give the reason for every `fail` and `not run`.
