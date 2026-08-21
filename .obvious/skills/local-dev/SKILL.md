---
name: local-dev
description: Build and run SimpleFrameworkApp (ASP.NET MVC 5 on .NET Framework 4.8) in the Windows repo sandbox
---

# Local Dev — SimpleFrameworkApp

Durable record of the onboarding run (2026-08-21). Environment below is baked into sandbox snapshot `windows-cmp_IiAZQh1k-bld_dbmSVXBO`.

## Environment
- Windows sandbox (Daytona), commands run as `NT AUTHORITY\SYSTEM`; shell is PowerShell.
- VS Build Tools 2022 (17.14.51.32402) with `WebBuildTools` workload — MSBuild at `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe` (includes `Microsoft.WebApplication.targets` and Web Deploy V3).
- `nuget.exe` at `C:\tools\nuget.exe`.
- IIS Express 10 at `C:\Program Files\IIS Express\iisexpress.exe`.
- .NET Framework 4.8.1 runtime present (release 533320). No `dotnet` SDK — this project cannot use it.
- No Docker, no database needed.

## Steps (from repo root)
1. Restore: `C:\tools\nuget.exe restore SimpleFrameworkApp.sln` (~13 s, 14 packages to `packages\`).
2. Build: `& 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe' SimpleFrameworkApp.sln /p:Configuration=Release /v:m /nologo` (~11 s, exit 0, output in `bin\`).
3. Run: `Start-Process 'C:\Program Files\IIS Express\iisexpress.exe' -ArgumentList '/path:C:\Users\daytona\work\SimpleFrameworkApp','/port:8080' -WindowStyle Hidden` — app at http://localhost:8080/ (first dynamic request pays Razor-compile cost, allow ~10 s).
4. Verify: `/`, `/Home/About`, `/Home/Contact` return 200 with expected `<title>`; `/Home/NoSuchAction` returns 404; `/Content/bootstrap.css` returns 200.

## Pitfalls (learned the hard way)
- **Exec timeout:** each exec call caps at 600 s and the session pipe stays open while any child holds the console. Never launch long-lived processes (iisexpress) with `-NoNewWindow`/redirected output — use `-WindowStyle Hidden`. Long installs: launch detached, poll for completion.
- **Empty-body 500 on dynamic pages** (statics fine): `NT AUTHORITY\SYSTEM` lacks write access to `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files` (folder may not even exist). Fix: create it, then `icacls <folder> /grant 'SYSTEM:(OI)(CI)M'`. Applied in snapshot; re-apply after a sandbox reset.
- **Sandbox resets** wipe `C:\` entirely (toolchain, logs, evidence). Reinstall order: VS Build Tools (bootstrapper `https://aka.ms/vs/17/release/vs_BuildTools.exe`, args `--quiet --norestart --wait --nocache --add Microsoft.VisualStudio.Workload.WebBuildTools --includeRecommended`, ~3 min), `nuget.exe` from `https://dist.nuget.org/win-x86-commandline/latest/nuget.exe`, IIS Express 10 amd64 MSI from Microsoft Download Center (id 48264, `msiexec /i <msi> /qn /norestart`), then ACL fix, restore, build.
- **Headless Edge screenshots fail** (exit 1002) — use HTTP checks as evidence.
- **NuGet audit warnings** (jQuery 3.4.1, jQuery.Validation 1.17.0, Newtonsoft.Json 12.0.2 CVEs) are pre-existing and non-fatal; do not "fix" them as part of unrelated tasks.

## Evidence from onboarding run
- MSBuild Release exit 0; `bin\SimpleFrameworkApp.dll` + deps + `bin\roslyn` produced.
- HTTP: `/` 200 (title `Home Page for Sample Fx App - My ASP.NET Application`), `/Home/About` 200, `/Home/Contact` 200, `/Home/NoSuchAction` 404, `/Content/bootstrap.css` 200, `/favicon.ico` 200.
- HTML captures saved to `C:\tools\evidence\{index,Home_About,Home_Contact}.html` (wiped on sandbox reset; regenerate with the verify step).
