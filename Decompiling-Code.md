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
