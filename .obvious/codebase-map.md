# Codebase Map — SimpleFrameworkApp

Single-project ASP.NET MVC 5 solution (`SimpleFrameworkApp.sln` → `SimpleFrameworkApp.csproj`). All C# sources are compiled into one web assembly; there are no sub-apps, no database, no tests.

| Path | Contents / Purpose |
|---|---|
| `App_Start/` | MVC startup config — `RouteConfig.cs` (default route `{controller}/{action}/{id}` → Home/Index), `BundleConfig.cs` (CSS/JS bundling), `FilterConfig.cs` (registers global filters, e.g. `HandleErrorAttribute`) |
| `Controllers/` | `HomeController.cs` — actions `Index`, `About`, `Contact` (set `ViewBag.Message`, return Razor views) |
| `Views/` | Razor views — `Home/Index.cshtml`, `Home/About.cshtml`, `Home/Contact.cshtml`; `Shared/_Layout.cshtml` (Bootstrap navbar + footer), `Shared/Error.cshtml`; `_ViewStart.cshtml` (sets layout); `Web.config` (Razor host config) |
| `Content/` | Bootstrap 3.4.1 CSS (+ maps, theme) and `Site.css` — served as static files via bundles |
| `Scripts/` | Client libraries from NuGet — jQuery 3.4.1 (+ validation, unobtrusive validation), Modernizr 2.8.3 |
| `fonts/` | Glyphicons Halflings font files used by Bootstrap |
| `Properties/` | `AssemblyInfo.cs` (assembly metadata); `PublishProfiles/` is empty in git |
| `.github/workflows/` | `build.yml` — CI on push to `master`: `nuget restore` → `msbuild Release` → filesystem publish → Azure WebApp deploy (secret-gated) → artifact upload |
| Repo root | `SimpleFrameworkApp.sln` / `.csproj` (net48, ToolsVersion 15, `packages.config`-style), `Web.config` + `Web.Debug/Release.config` transforms, `Global.asax(.cs)` (app startup: routes, filters, bundles), `packages.config` (14 NuGet deps), `README.md`, `.gitignore` (standard VS template) |

Compiled output: `bin/` (gitignored). NuGet packages restore to `packages/` (gitignored).
