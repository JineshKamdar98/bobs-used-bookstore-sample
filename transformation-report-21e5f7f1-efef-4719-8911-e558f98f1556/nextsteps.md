# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a NuGet package restore to ensure all dependencies are resolved correctly before proceeding:

```bash
dotnet restore
```

Review the output for any warnings about deprecated or incompatible packages. If any packages targeting the old .NET Framework are present, consider finding their cross-platform equivalents on [NuGet](https://www.nuget.org).

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types, obsolete APIs, or platform compatibility.

---

## 3. Run Unit Tests

Execute the test project `Bookstore.Domain.Tests` to verify that domain logic behaves as expected after migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test output carefully. Any failing tests may indicate behavioral differences introduced by the migration to cross-platform .NET.

---

## 4. Validate the Data Layer

The `Bookstore.Data` project likely contains database access logic. Verify the following:

- **Connection strings** are correctly configured in `appsettings.json` or environment variables, and are not relying on Windows-specific configuration sources such as the legacy `ConfigurationManager` with `.config` files.
- **Entity Framework migrations** (if applicable) are up to date. Run the following to check:

```bash
dotnet ef migrations list --project app/Bookstore.Data
```

If migrations need to be applied:

```bash
dotnet ef database update --project app/Bookstore.Data
```

---

## 5. Validate the Web Project

Run the `Bookstore.Web` project locally to confirm it starts and serves requests correctly:

```bash
dotnet run --project app/Bookstore.Web --configuration Release
```

Check the following:

- The application starts without runtime exceptions.
- All routes resolve as expected.
- Static assets are served correctly.
- Any authentication or session middleware is functioning properly.
- Logging output does not contain errors related to missing services or misconfigured middleware.

---

## 6. Validate the CDK Project

The `Bookstore.Cdk` project appears to contain infrastructure-as-code definitions. Verify that the CDK project synthesizes correctly:

```bash
dotnet build app/Bookstore.Cdk/Bookstore.Cdk.csproj --configuration Release
```

If using AWS CDK, run the following to confirm the stack synthesizes without errors:

```bash
cdk synth
```

Review the synthesized output for any resource configurations that may need to be updated to reflect the new cross-platform .NET runtime (for example, updating Lambda runtime identifiers from `dotnetcore3.1` to `dotnet8`).

---

## 7. Check for Platform-Specific Code

Even without build errors, runtime issues can arise from platform-specific code that compiled successfully but behaves differently on Linux or macOS. Search the codebase for the following:

- Use of `System.Windows` namespaces.
- Windows registry access (`Microsoft.Win32.Registry`).
- Hardcoded Windows file path separators (`\`). Replace with `Path.Combine` or `Path.DirectorySeparatorChar`.
- Any P/Invoke calls targeting Windows-only native libraries.

---

## 8. Review Target Framework Monikers

Confirm that all projects are targeting a supported and consistent version of .NET. Open each `.csproj` file and verify the `<TargetFramework>` element is set appropriately, for example:

```xml
<TargetFramework>net8.0</TargetFramework>
```

For the web project, ensure it uses:

```xml
<TargetFramework>net8.0</TargetFramework>
```

Mixing target frameworks across projects in the same solution can cause subtle compatibility issues at runtime.