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

Run a full NuGet package restore to ensure all dependencies are resolved correctly in the new target framework.

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages that may need to be updated.

---

## 2. Build the Entire Solution

Perform a full solution build to confirm there are no compilation issues.

```bash
dotnet build --configuration Release
```

Address any warnings that appear, particularly those related to nullable reference types or obsolete APIs, as these can indicate areas that may cause runtime issues.

---

## 3. Run the Unit Tests

Execute the test project to verify that existing business logic behaves as expected after the migration.

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated before proceeding, as they may indicate behavioral regressions introduced during the transformation.

---

## 4. Verify Runtime Behavior of the Web Project

Run the web application locally to confirm it starts and operates correctly.

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:

- The application starts without exceptions.
- Key pages and routes load as expected.
- Any database connections configured in `Bookstore.Data` are functioning correctly.
- Authentication or authorization flows, if present, work as intended.

---

## 5. Validate the Data Layer

If `Bookstore.Data` uses Entity Framework Core, confirm that migrations are up to date and the database schema is consistent.

```bash
dotnet ef migrations list --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

If the database needs to be updated to match the current model:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Review it to ensure that any environment-specific configuration (such as region, account identifiers, or resource names) is correctly set for the target deployment environment. Confirm that the AWS CDK version referenced is compatible with the .NET version now being targeted.

---

## 7. Check Configuration Files

Review `appsettings.json` and any environment-specific configuration files (`appsettings.Development.json`, `appsettings.Production.json`) to ensure:

- Connection strings are valid for the target environment.
- Any paths or settings that were Windows-specific have been updated to be cross-platform compatible.
- Secrets are not stored directly in configuration files.

---

## 8. Cross-Platform Validation

Since this is a cross-platform migration, if your development environment is Windows, consider running the build and tests on a Linux or macOS environment to confirm there are no platform-specific issues such as:

- File path separator assumptions (`\` vs `/`).
- Case-sensitive file references.
- Platform-specific API usage that may have been present in the legacy code.