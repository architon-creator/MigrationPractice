---
name: codebuild-dotnet
description: Check and update AWS CodeBuild settings for a .NET upgrade. Use when a repository has buildspec files or builds with CodeBuild.
---

# CodeBuild for .NET upgrades

## 1. Inspect
- All `buildspec*.yml` files, `runtime-versions`, Dockerfiles and build scripts.
- Pipeline and infrastructure code that sets the build image, compute type, privileged mode or environment variables.
- Settings kept only in AWS: ask the owner. Do not change AWS resources.

## 2. Choose how to get the target SDK
Check the current AWS "available runtimes" documentation. In December 2026, .NET 7 was not in the preinstalled runtime list.

| Option | Use when | Check |
|---|---|---|
| Preinstalled runtime | The image provides the target SDK | Image and `runtime-versions` match |
| Build inside the official SDK image | The project already builds with Docker | Docker support and registry access |
| Install a pinned SDK | A managed image lacks the SDK | Download access is approved |

Report the chosen option and get approval before changing the build image or adding a download.

## 3. Pinned SDK example
Merge into the existing buildspec; do not replace it. Confirm the version with the owner and keep it consistent with `global.json`.

```yaml
version: 0.2
env:
  variables:
    DOTNET_SDK_VERSION: "7.0.410"
phases:
  install:
    commands:
      - curl -sSfL https://dot.net/v1/dotnet-install.sh -o /tmp/dotnet-install.sh
      - bash /tmp/dotnet-install.sh --version "$DOTNET_SDK_VERSION" --install-dir "$HOME/.dotnet"
      - export DOTNET_ROOT="$HOME/.dotnet"
      - export PATH="$DOTNET_ROOT:$PATH"
      - dotnet --version
```

## 4. Rules
- Keep existing test, scan, artifact and deployment steps. Never remove a check to make a build pass.
- No secrets in buildspec files.
- Restore only from approved NuGet sources.
- Do not start builds or pipelines.

## 5. Verify
- The build log shows the expected SDK version.
- Build, tests and vulnerability checks run.
- Artifacts and runtime images target the expected version.
- Mark anything not run in CodeBuild as `not verified`. A local build is not proof.
- Record how to return to the previous build settings.
