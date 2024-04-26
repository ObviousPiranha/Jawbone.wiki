## .NET

Download and install the latest [.NET SDK](https://dot.net/).

Set the environment variable `MSBuildSdksPath` to the full path of the SDK that was just installed. For example, if SDK version 8.0.100 was installed, the value will resemble `C:\Program Files\dotnet\sdk\8.0.100\Sdks`.

## Visual Studio Code

Download, install, and run [Visual Studio Code](https://code.visualstudio.com/).

Visit the extensions, search and install the extension named [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp).

**Do not install the extension C# Dev Kit.** It will bring in other packages that will cause problems.

Once the C# extension is installed, edit your settings by pushing `CTRL` + `,`. Search for the option "Use Omnisharp" and enable it. Also search for and enable "Omnisharp: Use Modern Net". Restart/reload as directed.