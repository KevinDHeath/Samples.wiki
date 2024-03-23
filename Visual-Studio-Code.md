See [Installed Software](https://github.com/KevinDHeath/Samples/wiki/Software#visual-studio) for a list of extensions I have installed.\
See [User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings) for configuration options.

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

<details><summary>CLI examples</summary>

---

```powershell
cd [repository folder]
dotnet new list # List all template types
dotnet new [type] --help # Specific options

dotnet new gitignore
dotnet new sln --name Samples

git init
git remote add origin https://github.com/KevinDHeath/Samples.git
git branch -M main
code .  # Start VS Code

md src
cd src

dotnet new webapi --name WebAPI -controllers
cd ..
dotnet sln add src\WebAPI\WebAPI.csproj

dotnet list package # List referenced packages
git remote set-url origin https://github.com/KevinDHeath/Samples # Repo name change
```

- Install Entity Framework Tools
```powershell
dotnet tool install --global dotnet-ef
dotnet-ef
dotnet tool update --global dotnet-ef
```

- Create SQLite database
```powershell
cd src\BlazorUI
dotnet-ef migrations add InitialCreate
dotnet-ef database update
-or-
dotnet-ef migrations remove
```

</details>

<details><summary>C# Dev Kit</summary>

---
- [Using .NET in Visual Studio Code](https://code.visualstudio.com/docs/languages/dotnet)
- [Working with C#](https://code.visualstudio.com/docs/languages/csharp)
- [Getting Started with C# in VS Code](https://code.visualstudio.com/docs/csharp/get-started)
- [Testing with C# Dev Kit](https://code.visualstudio.com/docs/csharp/testing)

<details><summary>Release configuration builds in VS Code</summary>

- [Reference link](https://stackoverflow.com/questions/77701021/how-do-i-setup-dotnet-release-config-build-in-visual-studio-code-with-c-sharp-de)

1. In the command pallet select `.NET: Generate Assets for Build and Debug` to generate a `.vscode\tasks.json` file.\
   Modify .vscode\tasks.json - copy to add\
2. "Tasks: Run Task" / "dotnet build release".

`tasks.json`

</details>

<details><summary>Define .runsettings for unit test execution</summary>

- [Reference link](https://github.com/microsoft/vscode-dotnettools/issues/156)

1. In Settings, search for `.runsettings` *(Extensions > C# > Debugger > Dotnet > Unit Tests: Run Settings Path)*2. Enter the path relative to the root folder, e.g.: `tests\unittest.runsettings`
3. Clear all existing test results and reload VS Code.
4. The output window for `C# Dev Kit - Test Explorer` should show 'Using custom runsettings file at: ...'

`settings.json`\
`dotnet.unitTests.runSettingsPath": ".\\tests\\unittest.runsettings",`

</details>

---

- [Most or all Blazor components show up with warnings](https://code.visualstudio.com/docs/csharp/cs-dev-kit-faq#_razor-editor)
```powershell
Installing Razor Telemetry Version = 7.0.0-preview.24165.1...
Platform: win32, x86_64
Downloading package 'Razor Language Server Telemetry (Windows / x64)' (9680 KB).................... Done!
Validating download...
Integrity Check succeeded.
Installing package 'Razor Language Server Telemetry (Windows / x64)'
Finished
```
- [VSCode shows error for WPF project](https://github.com/dotnet/vscode-csharp/issues/5958)\
[The name 'InitializeComponent' does not exist in the current context (CS0103), MainWindow.xaml.cs](https://github.com/dotnet/vscode-csharp/issues/6863)


</details>