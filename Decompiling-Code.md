A click on an item in assembly tree will open the decompiled code of that item in a new editor tab:

![Assembly Tree Item](images/decompiling/ilspy_vscode_decompileTree.png)

![Assembly Tree Item](images/decompiling/ilspy_vscode_decompileEditor.png)

Same works for items in [search](Searching-for-Symbols) result and [analyzer](Analyzing-Relationship-between-Symbols) result trees.

## Choosing Output Language

You may choose different output languages for decompilation output, either different generations of C#, or direct IL code.

When a view with decompiled code is active, click the output language button in status bar:

![Output Language Status Bar Button](images/assembly-tree/ilspy_vscode_outputLanguageButton.png)

Then a list of available languages and language generations opens. Choose the one you like, the active decompilation view updates immediately.

![Output Language List](images/assembly-tree/ilspy_vscode_outputLanguageList.png)

Output language can also be changed globally in VS Code settings:

![Output Language Setting](images/assembly-tree/ilspy_vscode_outputLanguageSetting.png)

## Navigating in decompiled code

The editor tab with decompiled code supports navigating to other symbols by `Ctrl+Click` (or `Cmd+Click` on macOS) or through "Go to Definition" from context menu, as you are used to in usual code editors:

![Go to Definition in decompiled code](images/decompiling/ilspy_vscode_decompileEditor_gotoDefinition.png)

This will navigate to the (decompiled) code of the chosen symbol, loading the target assembly on-demand and selecting it in assembly tree.

Also the Outline view of Visual Studio Code is supported for a decompiled type or member, as well as the "quick outline" you reach through `Ctrl+Shift+O` (or `Cmd+Shift+O` on macOS):

![Quick Outline](images/decompiling/ilspy_vscode_decompileEditor_quickOutline.png)

## Exporting Code to your File System

You can export the code of a whole assembly as a .NET project or into a single file through the assembly tree, by choosing the corresponding command in context menu:

![Export an assembly](images/assembly-tree/ilspy_vscode_exportAssembly.png)

Click the "Save" button, choose a target directory on your file system and wait for the confirmation popup. Then the output can be seen:

![Exported project on file system](images/assembly-tree/ilspy_vscode_exportAssemblyResults.png)
