# ASP.NET Core Student Management Lab

Academic .NET 8 MVC lab with student controllers, service interfaces, models and Razor views.

**Repository:** `aspnet-core-student-management-lab`  
**Technology:** .NET 8, C#, ASP.NET Core MVC, Razor  
**Visibility:** Public  

**Project status:** Learning project.

## Scope and learning outcomes

- Student controllers, models and service interfaces.
- Razor views and static content in a .NET 8 workspace.

## Project workflow

HTTP request → student controller/service → model → Razor view.

## Repository structure

- [`Controllers`](Controllers)
- [`Models`](Models)
- [`Views`](Views)
- [`wwwroot`](wwwroot)
- [`BaiThucHanh1.csproj`](BaiThucHanh1.csproj)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Install the .NET 8 SDK, review local configuration, then run from the root:

```bash
dotnet restore BaiThucHanh1.csproj
dotnet run --project BaiThucHanh1.csproj
```

### Build

```bash
dotnet restore BaiThucHanh1.csproj
dotnet build BaiThucHanh1.csproj
dotnet run --project BaiThucHanh1.csproj
```

## Maintenance and limitations

Use synthetic student data and review settings before deployment.

## Verification checklist

Run dotnet build after restore, launch the app and exercise student list/forms with fictitious records. Confirm validation handling of incomplete input.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
