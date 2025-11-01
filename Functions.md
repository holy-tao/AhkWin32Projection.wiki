Rather than emitting global functions, functions (and global constants) are all static to a class named after their relevant namespace. These classes live in files called `Apis.ahk` in their relevant directories. This decision was made to improve readability and to prevent the interpreter from allocating global variables which are never used.

To use these methods, simply `#Include` the relevant `Apis` file and call them:
```autohotkey
#Include <AhkWin32Projection\Windows\Win32\Graphics\Gdi\Apis>

hDC := Gdi.GetDC(0)
; Do stuff ...
Gdi.ReleaseDC(0, hDC)
```

For methods that set the [last error](https://www.autohotkey.com/docs/v2/Variables.htm#LastError), the error value is cleared before `DllCall` is invoked and checked immediately afterwards. If it is nonzero (that is, if an error occurred), an [`OSError`](https://www.autohotkey.com/docs/v2/lib/Error.htm#OSError) is thrown.

> [!TIP]
> If your script uses many methods from non-core Dlls, peformance can be improved dramatically by loading the DLLs [explicitly](https://www.autohotkey.com/docs/v2/lib/DllCall.htm#load) either by calling [`LibraryLoader.LoadLibrary`](./Windows/Win32/System/LibraryLoader/Apis.ahk) or by using the [`#DllLoad`](https://www.autohotkey.com/docs/v2/lib/_DllLoad.htm) directive.
> Otherwise, `DllCall` will load and unload the DLLs before and after every API call.

### Strings

#### As Arguments
Strings can be passed to arguments of type `PSTR*` or `PWSTR*` as AutoHotkey variables or literals. In this case, a pointer to the internal memory store is obtained via [`StrPtr`](https://www.autohotkey.com/docs/v2/lib/StrPtr.htm):
```autohotkey
#Include <AhkWin32Projection\Windows\Win32\UI\WindowsAndMessaging\Apis>
#Include <AhkWin32Projection\Windows\Win32\UI\Controls\Dialogs\Apis>

WindowsAndMessaging.RegisterWindowMessageW("commdlg_help")
WindowsAndMessaging.RegisterWindowMessageW(Dialogs.HELPMSGSTRING)
```

You can still pass a string pointer, buffer, or buffer-like object to string arguments; you might prefer this method for performance reasons. Strings passed as AHK variables are not encoded; they will always use UTF-16. As such, to use ANSI methods, you must encode the string yourself and pass a pointer to a buffer.

#### As Return Values
Methods which _return_ strings return their pointers, you can obtain the value with [`StrGet`](https://www.autohotkey.com/docs/v2/lib/StrGet.htm). This is because callers may be interested in the pointer to the returned string rather than its contents, and because copying long strings is slow. For example, when using the return value of one function as an argument to another, it is faster to pass a pointer to the string directly than it would be to create a copy of a string and obtain its pointer after.

### Notes
- Wrapper function inputs apart from strings are not sanitized or type checked.
- Reserved parameters, when marked in the metadata, are omitted from generated function signatures. As such, signatures may differ _slightly_ from the function signatures in Microsoft's documentation.
- In cases where parameter names conflict with reserved words ("this", "in", etc), an underscore is appended to the parameter name.
