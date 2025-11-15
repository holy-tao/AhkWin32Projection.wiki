The [fetch script](https://github.com/holy-tao/AhkWin32Projection/blob/main/Scripts/Fetch-AhkWin32.ps1) allows projects to include only the necessary files. You may prefer this approach over a library-based one if you intend to share or compile your script and don't want it to depend on 31,000-file repository. The fetch script is conceptually similar to the CsWin32 `NativeMethods.txt` source generation [scheme](https://microsoft.github.io/CsWin32/docs/getting-started.html); you specify the types that you want, and the script will download only those types and their dependencies.

> [!IMPORTANT]
> The fetch script requires [PowerShell 7+](https://github.com/PowerShell/PowerShell) (`pwsh.exe`). See [Microsoft's install page](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows) for details on how to install it.

The script will also emit a `Win32.includes.ahk` file which consists of a series of [`#Include`](https://www.autohotkey.com/docs/v2/lib/_Include.htm) directives that will import all of the types you specify, providing a single entry point into the bindings. In your AutoHotkey script, all you need to do is include the includes file:
```autohotkey
#Include ./Lib/Win32.includes.ahk
```

## Usage
The script takes either a list of types or a path to a file containing a list of types and downloads them into an output directory, `.\lib` by default.  The script requires fully qualified type names. If using a file, enter one fully qualified name per line. Blank lines are ignored. The script will parse the `#Include` directives in the downloaded files in order to identify and download script dependencies.

> [!NOTE]
> Because `#Include` directives aren't generated for enums (all methods and structs just use the primitive `uint` values), enums will never be identified as dependencies for types that use them. If you want enums, you'll need to explicitly tell the script to grab them.

```pwsh
# Minimal: fetch a single type into .\lib
.\Fetch-AhkWin32.ps1 -Types "Windows.Win32.Networking.WinHttp.IWinHttpRequest"
```
```pwsh
# Multiple types
.\Fetch-AhkWin32.ps1 -Types "Windows.Win32.UI.Shell.SHELLFLAGSTATE","Windows.Win32.UI.WindowsAndMessaging.HWND"
```
The script will pull files from the [latest release](https://github.com/holy-tao/AhkWin32Projection/releases/latest) by default, but you can anchor it to a tag or a branch (e.g. `main`) if you prefer.
```pwsh
# Pin to a specific version
.\Fetch-AhkWin32.ps1 -Types "Windows.Win32.Networking.WinHttp.IWinHttpRequest" -tag "v3.0.0-alpha" -branch ""
```
```pwsh
# Fetch from a file (one type per line)
.\Fetch-AhkWin32.ps1 -TypesFile .\types.txt
```
```pwsh
# Custom output directory and branch (always uses HEAD)
.\Fetch-AhkWin32.ps1 -TypesFile .\types.txt -OutDir .\external -Branch main
```

The script may still fetch a large number of dependencies! Com Interfaces and Api proxy types tend to have long dependency chains.

### Parameters
You ***must*** pass one of the following parameters:
* `Types`: a list of fully-qualified type names to fetch
* `TypesFile`: the path, relative or absolute, to a text file containing the fully-qualified names of the types to fetch, one per line. An example file might look like: 
```plaintext
Windows.Win32.Networking.WinHttp.IWinHttpRequest
Windows.Win32.Networking.WinHttp.IWinHttpRequestEvents
Windows.Win32.System.Com.Apis
```

The following parameters are optional:
* `Tag`: the release tag which points to the version you want to use. This can be an actual tag (e.g. `v3.0.0-alpha`), or the string `latest`, which will cause the script to use the latest release. The default value is `latest`.
* `Branch`: the branch whose HEAD should be used. Specify `main` to use the absolute latest code. Note `Tag` takes precedence over `Branch` and `Branch` has no default; to pull from a branch, you must make `Tag` empty
* `OutDir`: the output directory in which to place the files. Defaults to `./lib`. Will be created if it does not exist.
* `Force`: flag indicating that the script should overwrite existing files if it encounters any.

### Prefer AutoHotkey?
Don't we all. Modify the following script to run updates transparently.
```autohotkey
#Requires AutoHotkey v2.0

FetchAhkWin32(){
	; List the types you want to fetch here
	types := [
		"Windows.Win32.UI.Controls.Dialogs.CHOOSECOLORW",
		"Windows.Win32.UI.Controls.Dialogs.CHOOSECOLOR_FLAGS",
		"Windows.Win32.UI.Controls.Dialogs.Apis",
		"Windows.Win32.UI.Controls.Dialogs.COMMON_DLG_ERRORS"
	]

	scriptLink := "https://raw.githubusercontent.com/holy-tao/AhkWin32Projection/refs/heads/main/Scripts/Fetch-AhkWin32.ps1"
	scriptPath := Format("{1}\Fetch-AhkWin32.ps1", A_Temp)
	typesFilePath := Format("{1}\AhkWin32Types.txt", A_Temp)

	RunWait(Format("pwsh.exe -Command `"{1}`"", 
		Format("Invoke-WebRequest -Uri '{1}' -OutFile '{2}'", scriptLink, scriptPath)
	))

	typesFile := FileOpen(typesFilePath, "w", "UTF-8")
	for(fqn in types){
		typesFile.WriteLine(fqn)
	}
	typesFile.Close()
	
	RunWait(Format("pwsh.exe -NoProfile -ExecutionPolicy Bypass -File {1} -TypesFile {2} -OutDir {3} -Force", 
		scriptPath, 
		typesFilePath,
		Format("{1}\lib", A_WorkingDir)
	))
	FileDelete(scriptPath)
	FileDelete(typesFilePath)
}

if(A_ScriptName == "FetchAhkWin32.ahk"){
	FetchAhkWin32()
}
```