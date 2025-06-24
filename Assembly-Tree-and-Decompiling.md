# Assembly Tree and Decompiling

## Using the Assembly Tree

After successful start you will see new "ILSpy" commands in VS Code's Command Palette (Ctrl+Shift+P):

![ILSpy in Command Palette](images/assembly-tree/ilspy_vscode_commandPalette.png)

You can either select an assembly file present in your workspace or choose any assembly file on your system. After selection the assembly will be shown in a new Explorer view "ILSpy: Assemblies":

![Assembly Tree](images/assembly-tree/ilspy_vscode_assemblyTree.png)

The tree view allows to explore the namespaces, members and types of the assembly. Click on an item will decompile the member on-demand and show its C# or IL code in an editor view.

## Choosing Output Language

You may choose different output languages for decompilation output, either different generations of C#, or direct IL code.

When a view with decompiled code is active, click the output language button in status bar:

![Output Language Status Bar Button](images/assembly-tree/ilspy_vscode_outputLanguageButton.png)

Then a list of available languages and language generations opens. Choose the one you like, the active decompilation view updates immediately.

![Output Language List](images/assembly-tree/ilspy_vscode_outputLanguageList.png)

Output language can also be changed globally in VS Code settings:

![Output Language Setting](images/assembly-tree/ilspy_vscode_outputLanguageSetting.png)

## Auto-loaded Dependencies in Assembly Tree

When viewing assemblies and their types and members, the extension might need to load additional assemblies to properly resolve types from dependencies. This usually happens in the background, but if the _"Auto-load Dependencies"_ setting is active (default), those additional dependencies are also shown in assembly tree with blue color:

![Auto-load Dependencies Setting](images/assembly-tree/ilspy_vscode_autoLoadDependenciesSetting.png)

![Auto-load Assemblies in Assembly Tree](images/assembly-tree/ilspy_vscode_autoLoadedAssemblies.png)

This behavior is similar to ILSpy desktop application, apart from one detail: They are shown only temporarily and will disappear again after restart, even if the assembly list itself is persisted.
