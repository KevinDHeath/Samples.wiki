
<details><summary>C# Dev Kit</summary>

---

<details><summary>Define .runsettings for unit test execution</summary>

- [Reference link](https://github.com/microsoft/vscode-dotnettools/issues/156)

1. In Settings, search for `.runsettings` *(Extensions > C# > Debugger > Dotnet > Unit Tests: Run Settings Path)*2. Enter the path relative to the root folder, e.g.: `tests\unittest.runsettings`
3. Clear all existing test results and reload VS Code.
4. The output window for `C# Dev Kit - Test Explorer` should show 'Using custom runsettings file at: ...'

`settings.json`

</details>

<details><summary>Release configuration builds in VS Code</summary>

- [Reference link](https://stackoverflow.com/questions/77701021/how-do-i-setup-dotnet-release-config-build-in-visual-studio-code-with-c-sharp-de)

1. In the command pallet select `.NET: Generate Assets for Build and Debug` to generate a `.vscode\tasks.json` file.\
   Modify .vscode\tasks.json - copy to add\
2. "Tasks: Run Task" / "dotnet build release".

`tasks.json`

</details>

</details>
