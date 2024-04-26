## .NET

Download and install the latest [.NET SDK](https://dot.net/).

Ensure that the folder containing `dotnet.exe` was added to the `PATH` environment variable.

Set the environment variable `MSBuildSdksPath` to the full path of the SDK that was just installed. For example, if SDK version 8.0.100 was installed, the value will resemble `C:\Program Files\dotnet\sdk\8.0.100\Sdks`.

## Visual Studio Code

### Installation

Download, install, and run [Visual Studio Code](https://code.visualstudio.com/).

Visit the extensions sidebar. Search and install the extension named [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp).

**Do not install the extension C# Dev Kit.** It will bring in other packages that will cause problems.

Once the C# extension is installed, edit your settings by pushing `CTRL` + `,`. Search for the option "Use Omnisharp" and enable it. Also search for and enable "Omnisharp: Use Modern Net". Restart/reload as directed.

### Create New Console Project

From terminal, run the following:

    dotnet new console -n MyNewProject
    code MyNewProject

If everything prior to this was configured correctly, this prompt _should_ appear on its own. Click yes.

![Screenshot from 2024-04-25 19-43-14](https://github.com/ObviousPiranha/Jawbone/assets/290188/457b0cc7-067a-413a-8051-ee2c7e0ff2b8)

If it does not appear, summon the command palette (press `F1` or `CTRL` + `SHIFT` + `P`). Search for ".NET: Generate Assets for Build and Debug" and run it. If this command is missing, the C# extension may not be properly installed. If the command shows up but fails when run, audit environment variables and restart the IDE.

Successful generation of assets will result in the folder `.vscode` being created. Once that exists, press `F5` to build and run the project. The string `Hello, World!` will appear in the "Debug Console" at the bottom.

### Folders and Workspaces

Only a single C# project folder can be open/active at a time. When using File → Open Folder, always target the project root (which contains the `.csproj` file). Opening a folder that contains multiple projects will essentially break autocomplete, debugging, etc.

Working with multiple projects simultaneously requires workspaces. Select File → Open Folder for the first project. From there, select File → Add Folder to Workspace. When there are two or more folders open in a workspace, the project selector becomes available on the right side of the left half of the status bar at the bottom.

![Screenshot from 2024-04-25 20-46-54](https://github.com/ObviousPiranha/Jawbone/assets/290188/f2d36818-2a1d-4daf-9018-5501bba3db76)

Click it to show a dropdown of available projects.

![Screenshot from 2024-04-25 20-48-22](https://github.com/ObviousPiranha/Jawbone/assets/290188/5c636309-3fed-4ff7-b759-d013db3dfaa4)

Select File → Save Workspace As to save the workspace. Select File → Open Workspace from File to load the workspace again.