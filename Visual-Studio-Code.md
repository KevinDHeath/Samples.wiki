Visual Studio Code is a lightweight but powerful source code editor which runs on your desktop and is available
for Windows, macOS and Linux. It comes with built-in support for JavaScript, TypeScript and Node.js and has a
rich ecosystem of extensions for other languages and run-times (such as C++, C#, Java, Python, PHP, Go, .NET).\
See [Installed Software](https://github.com/KevinDHeath/Samples/wiki/Software#visual-studio) for a list of extensions I use.

<details><summary>Shortcuts</summary>

---
- `CRTL+/` Comment/Uncomment
- `CTRL+.` Quick fixes
- `CTRL+B` Toggle the sidebar visibility
- `CTRL+J` Toggle the panel visibility
- `CTRL+C` Shutdown `dotnet run`
- `F2` Rename with code refactoring
---

</details>

<details><summary>References</summary>

---

[User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings)

[VS Code Tutorial For C# Developers](https://www.youtube.com/watch?v=O4dCgYicoDg) <sub><sup>(YouTube)</sup></sub> Dec 12, 2023\
[Writing C# in VS Code Is Finally Awesome!](https://www.youtube.com/watch?v=a-dQYcA2qN4) <sub><sup>(YouTube)</sup></sub> Jun 8, 2023\
[VSCode for the C# Developer](https://www.youtube.com/watch?v=IlluGh16OKg) <sub><sup>(YouTube)</sup></sub> Jun 7, 2023

---

</details>

<details><summary>C# Dev Kit</summary>

---

[Using .NET in Visual Studio Code](https://code.visualstudio.com/docs/languages/dotnet)\
[Working with C#](https://code.visualstudio.com/docs/languages/csharp)\
[Getting Started with C# in VS Code](https://code.visualstudio.com/docs/csharp/get-started)\
[Testing with C# Dev Kit](https://code.visualstudio.com/docs/csharp/testing)

<details><summary>CLI examples</summary>

```powershell
cd [repository folder]
dotnet new list # List all template types
dotnet new [type] --help # Specific options

dotnet new gitignore
dotnet new sln --name Samples

md src
cd src

dotnet new webapi --name WebAPI -controllers
cd ..
dotnet sln add src\WebAPI\WebAPI.csproj

dotnet list package # List referenced packages
code . # Start VS Code
```

</details>

<details><summary>Launch ASP.NET Core API with no browser</summary>

- `Properties\launchSetting.json` [Reference](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-8.0#development-and-launchsettingsjson)

1. Open the file in the Properties folder of the project.
2. Under the profiles section change `"launchBrowser": true` to `"launchBrowser": false`
   for either `http` or `https` depending on the profile being used.

</details>

<details><summary>Release configuration build in VS Code</summary>

- `.vscode\tasks.json` [Reference](https://stackoverflow.com/questions/77701021/how-do-i-setup-dotnet-release-config-build-in-visual-studio-code-with-c-sharp-de)

1. In the command pallet select `.NET: Generate Assets for Build and Debug` to generate a `.vscode\tasks.json` file.
2. Open the file and copy the generated task with a label of `dotnet build release`.
3. Add `"--configuration=Release"` to the `args` section.
4. To execute a release build use the command palette "Tasks: Run Task" / "dotnet build release".

</details>

<details><summary>Define .runsettings for unit test execution</summary>

- `.vscode\settings.json` [Reference](https://github.com/microsoft/vscode-dotnettools/issues/156)

1. In VSCode settings, search for `.runsettings` *(Extensions > C# > Debugger > Dotnet > Unit Tests: Run Settings Path).\
Enter the path relative to the root folder, e.g.: `tests\unittest.runsettings`
3. Clear all existing test results and restart VS Code.
4. The output window for `C# Dev Kit - Test Explorer` should show 'Using custom runsettings file at: ...'

`dotnet.unitTests.runSettingsPath": ".\\tests\\unittest.runsettings",`

</details>

---
**Issues:**

[Most or all Blazor components show up with warnings](https://code.visualstudio.com/docs/csharp/cs-dev-kit-faq#_razor-editor)
```powershell
Installing Razor Telemetry Version = 7.0.0-preview.24165.1...
Platform: win32, x86_64
Downloading package 'Razor Language Server Telemetry (Windows / x64)' (9680 KB).................... Done!
Validating download...
Integrity Check succeeded.
Installing package 'Razor Language Server Telemetry (Windows / x64)'
Finished
```
[VSCode shows error for WPF project](https://github.com/dotnet/vscode-csharp/issues/5958) -
"[The name 'InitializeComponent' does not exist in the current context (CS0103)](https://github.com/dotnet/vscode-csharp/issues/6863)"

---

</details>

<details><summary>.NET Tools</summary>

---

```powershell
# Code coverage ReportGenerator
dotnet tool install --global dotnet-reportgenerator-globaltool
-or-
dotnet tool update --global dotnet-reportgenerator-globaltool

reportgenerator -help

# Entity Framework Core
dotnet tool install --global dotnet-ef
-or-
dotnet tool update --global dotnet-ef

dotnet ef -help
```
---

</details>