# SimpleFrameworkApp — Agent Guide

## Repository
- **Repo:** `dashashifrina/SimpleFrameworkApp` (default branch: `master`)
- **What it is:** A sample ASP.NET MVC 5 web application, used to demonstrate GitHub Actions CI for a .NET Framework app (originally from timheuner's blog sample — see README.md).
- **No database, no external services, no test projects.**

## Stack
| Component | Detail |
|---|---|
| Language | C# (.NET Framework 4.8, classic non-SDK-style `.csproj`) |
| Web framework | ASP.NET MVC 5.2.7 (System.Web, Razor `.cshtml` views) |
| Client assets | Bootstrap 3.4.1, jQuery 3.4.1, Modernizr 2.8.3 — delivered as NuGet packages (no npm/node) |
| Bundling | Microsoft.AspNet.Web.Optimization 1.1.3 (BundleConfig) |
| Package manager | NuGet, `packages.config` style (14 packages) |
| Build | MSBuild from VS 2022 Build Tools (`WebBuildTools` workload) |
| Local hosting | IIS Express 10 |
| CI | `.github/workflows/build.yml` — nuget restore + msbuild Release + publish + Azure WebApp deploy (needs `AZURE_WEBAPP_PUBLISH_PROFILE` secret) |

## Commands (Windows sandbox, from repo root)
| Task | Command |
|---|---|
| Restore packages | `C:\tools\nuget.exe restore SimpleFrameworkApp.sln` |
| Build (Release) | `& 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe' SimpleFrameworkApp.sln /p:Configuration=Release /v:m /nologo` |
| Build (Debug) | same with `/p:Configuration=Debug` |
| Run app | `Start-Process 'C:\Program Files\IIS Express\iisexpress.exe' -ArgumentList '/path:<repo-root>','/port:8080' -WindowStyle Hidden` then open http://localhost:8080/ |
| Stop app | `Stop-Process -Name iisexpress -Force` |
| Health check | `curl.exe -s -i http://localhost:8080/` returns `HTTP/1.1 200` |

App routes: `/` (Home/Index), `/Home/About`, `/Home/Contact`; unknown actions return 404. There is no dedicated health endpoint — the home page is the health check.

## Codebase Map
See `codebase-map.md` (repo has 8 top-level dirs, map kept separate).

## Local Verification Summary
Generated during onboarding run on 2026-08-21 (UTC):

- **Restore:** `nuget restore SimpleFrameworkApp.sln` — 14 packages installed, exit 0.
- **Build:** MSBuild Release — `bin\SimpleFrameworkApp.dll` + dependency DLLs + `bin\roslyn`, exit 0, zero warnings.
- **Run:** IIS Express 10 hosting repo root on port 8080 (HTTP).
- **Primary flow (server-rendered pages):**
  - `GET /` — 200, title `Home Page for Sample Fx App - My ASP.NET Application` (3019 bytes)
  - `GET /Home/About` — 200, title `About - My ASP.NET Application`
  - `GET /Home/Contact` — 200, title `Contact - My ASP.NET Application`
  - `GET /Home/NoSuchAction` — 404 (routing behaves)
  - `GET /favicon.ico` — 200; `GET /Content/bootstrap.css` — 200 (statics + bundles resolve)
- **Lint/typecheck/tests:** no linter or test project exists in the repo; the Release MSBuild build is the compile check. NuGet audit warns about known CVEs in jQuery 3.4.1, jQuery.Validation 1.17.0 and Newtonsoft.Json 12.0.2 (pre-existing; restore succeeds).

## Sandbox Snapshot
- **Snapshot/template ID:** `windows-cmp_IiAZQh1k-bld_dbmSVXBO`
- **Captured:** 2026-08-21T18:29:02.540Z
- **Baked-in state:** VS Build Tools 2022 (17.14.51.32402, WebBuildTools workload incl. web targets + Web Deploy V3), `C:\tools\nuget.exe`, IIS Express 10, restored `packages\`, Release build in `bin\`, `Temporary ASP.NET Files` ACL fix. Note: the snapshot operation stops running processes — restart the app with the Run command above (toolchain and filesystem state persist).

## Gotchas
- **Temporary ASP.NET Files:** dynamic (Razor) compilation needs write access to `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files`. Under `NT AUTHORITY\SYSTEM` the folder may not exist — create it and grant `SYSTEM:(OI)(CI)M`. Symptom: static files return 200 but every dynamic route returns an empty-body 500. Already fixed in the snapshot.
- **Old-style csproj:** must build with VS Build Tools MSBuild. The `dotnet` CLI is not installed and cannot build this project type.
- **IIS Express launch:** always start it detached (`-WindowStyle Hidden`). Launching with `-NoNewWindow` and redirected output hangs the exec session (600 s timeout) because iisexpress never exits.
- **Headless Edge** screenshot mode fails (exit 1002) in this sandbox — verify pages over HTTP instead.
- **Sandbox resets** wipe `C:\` (toolchain included). If that happens, reinstall: VS Build Tools bootstrapper (`https://aka.ms/vs/17/release/vs_BuildTools.exe --quiet --norestart --wait --add Microsoft.VisualStudio.Workload.WebBuildTools --includeRecommended`), nuget.exe (`https://dist.nuget.org/win-x86-commandline/latest/nuget.exe`), IIS Express 10 MSI (Microsoft Download Center id 48264), then re-apply the ACL fix.
