# Searching for Symbols

ILSpy extension allows to search for symbols (types, members) across all assemblies loaded in the tree. A search command is available in Command Palette

![Search in Command Palette](images/searching-for-symbols/ilspy_vscode_searchCommandPalette.png)

as well as on toolbar of "ILSpy: Assemblies" view:

![Search in Assembly Tree](images/searching-for-symbols/ilspy_vscode_searchCommandToolbar.png)

When clicking it a new input field appears asking for the term you want to search for. The search is case-insensitive:

![Input of search term](images/searching-for-symbols/ilspy_vscode_searchTermInput.png)

After pressing ENTER a new "ILSpy: Search Results" panel will open at the bottom:

![Search results](images/searching-for-symbols/ilspy_vscode_searchResults.png)

Similarly to the assembly tree you can click any entry to see the code of the symbol:

![Decompiled search result](images/searching-for-symbols/ilspy_vscode_searchResultDecompiled.png)

The result view groups all results of all searches performed during the session.

## Search from Text Editor

It's also possible to search for any word or selected text from an editor view:

![Search symbol from editor](images/searching-for-symbols/ilspy_vscode_searchTermInEditor.png)

Choose "Search with ILSpy" in editor's context menu:

!["Search with ILSpy" command](images/searching-for-symbols/ilspy_vscode_searchWithILSpyCommand.png)

Then the search opens with selected text or word at cursor:

![Search results](images/searching-for-symbols/ilspy_vscode_searchWithILSpyResults.png)
