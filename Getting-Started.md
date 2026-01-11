# Getting Started with PSSemanticRelease

## Installation

```powershell
Install-Module PSSemanticRelease -Scope CurrentUser
```

## First Release

```powershell
Invoke-SemanticRelease -DryRun
```

> Note: DryRun mode shows the release steps without making changes.

## Recommended Git Branch Setup

* main → production releases
* beta → prerelease for beta testing
* alpha → early prerelease