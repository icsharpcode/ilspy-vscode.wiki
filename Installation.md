Install ILSpy extension from official [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=icsharpcode.ilspy-vscode) or [Open VSX](https://open-vsx.org/extension/icsharpcode/ilspy-vscode).

![Extension in Marketplace](images/installation/ilspy_vscode_marketplace.png)

On installation Visual Studio Code might ask to additionally install [.NET Install Tool for Extension Authors](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.vscode-dotnet-runtime), which is by design and intended.

On first start a .NET runtime is automatically downloaded in the background. This is necessary to use ILSpy decompilation engine.

![Download of .NET Runtime](images/installation/ilspy_vscode_downloadNET.png)

The runtime is installed into a local VS Code directory and doesn't alter your system.

_There is one exception: On Linux systems this process might also install some dependencies of the runtime, which could involve adding/updating some packages._
