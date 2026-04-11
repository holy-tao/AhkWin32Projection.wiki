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

The return values of projection functions are not necessarily the same as the return values of the C functions they call. For example, many "Com-like" functions return `HRESULT` or occasionally `NTSTATUS` values and place their *logical* return value in an output parameter. In most cases, projected methods will return the *logical* return value, populating the output parameter automatically with a pointer of the appropriate type, and will use the `HRESULT` return value to [check for errors](#error-checking).

### Error Checking

The projection tries to provide intuitive error checking in all functions where it is possible. Nearly every projected function can throw an [`OSError`](https://www.autohotkey.com/docs/v2/lib/Error.htm#OSError) if an error is detected. The projection will check errors in the following cases:

- Functions which set [`LastError`](https://www.autohotkey.com/docs/v2/Variables.htm#LastError) will always check it and throw if it indicates an error.
  - If the function returns a `BOOL`, an error is only thrown if the `BOOL` is false *and* `LastError` has been set. This is because many of these functions may set `LastError` while still succeeding.
- Functions which return `HRESULT` values will throw for values other than [`S_OK`](https://learn.microsoft.com/en-us/windows/win32/seccrypto/common-hresult-values)
  - The exceptions to this rule are functions which can return error values in success paths - e.g. some enumerator functions will return an error code to indicate that they are out of elements. This requires annotations in the metadata, so may be inconsistent - see [win32metadata#1315](https://github.com/microsoft/win32metadata/issues/1315) and [win32metadata#1295](https://github.com/microsoft/win32metadata/issues/1295).
- Functions which return [`NTSATUS`](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-ntstatus-values) values will throw for values which indicate errors.
  - Note that functions will *not* throw errors for `NTSATUS` codes that indicate warnings; these may be suppressed entirely if the function has a logical return value.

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

### Handles

You can pass an `AhkWin32` handle to a function without first dereferencing it - generated functions will dereference it automatically.

### Variadic Functions

Variadic functions are supported, but because the metadata doesn't carry any type information about the variadic arguments (and sometimes such information cannot exist, for example for `printf` style functions), the variadic arguments themselves must be passed as `DllCall` type / value pairs:

```autohotkey
nChars := WindowsAndMessaging.wsprintfW(buf, "%d World! %s", "int", 42, "ptr", StrPtr("hello"))
result := StrGet(buf, "UTF-16")

MsgBox(result) ; "Hello World! 42"
```