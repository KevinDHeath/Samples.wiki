# C# Dev Kit

<details><summary>Define .runsettings for unit test execution</summary>

[Reference link](https://github.com/microsoft/vscode-dotnettools/issues/156)

1. In Settings, search for `.runsettings` *(Extensions > C# > Debugger > Dotnet > Unit Tests: Run Settings Path)*
2. Enter the path relative to the root folder, e.g.: `tests\unittest.runsettings`
3. Clear all existing test results and reload VS Code.
4. The output window for `C# Dev Kit - Test Explorer` should show 'Using custom runsettings file at: ...'

`settings.json`

</details>

---

<details><summary>tasks.json</summary>


[To do release build in VSCode](https://stackoverflow.com/questions/77701021/how-do-i-setup-dotnet-release-config-build-in-visual-studio-code-with-c-sharp-de)\
a. ".NET: Generate Assets for Build and Debug" produces tasks.json\
   Modify .vscode\tasks.json - copy to add\
b. "Tasks: Run Task" / "dotnet build release".

</details>
