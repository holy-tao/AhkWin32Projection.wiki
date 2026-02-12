The *class* is the fundamental unit of the Windows Runtime that consumers need to concern themselves with.

In general, using WinRT classes is idiomatic:
```autohotkey
#Include <AhkWin32Projection/Windows/Foundation/Uri>

addr := Uri.CreateUri("https://www.autohotkey.com")
MsgBox(String(addr.domain)) ; "autohotkey.com"
```

Some WinRT classes support no-argument constructors - in this case, you can simply call the class:
```autohotkey
xmlDoc := XmlDocument()
```

WinRT classes can also have static methods

## Working with WinRT Classes

### Strings

You may have noticed in the `Uri` example above that we must explicitly cast `domain` to a String. This is because WinRT strings are not like AutoHotkey or Win32 string types. Windows Runtime strings are immutable, reference-counted wide (UTF-16) strings represented by the [`HSTRING`](https://learn.microsoft.com/en-us/windows/win32/winrt/hstring) handle.

In the projection, `HSTRING` handles are marshalled back into AutoHotkey strings implicitly. This is for performance reasons - if you were to pass a handle returned from a method *back* into WinRT method, we would be copying strings of unknowable size repeatedly for no benefit. Instead, you must explicitly call `ToString()` or use [`String`](https://www.autohotkey.com/docs/v2/lib/String.htm) in order to read the underlying string out of the `HSTRING`'s internal buffer.

The projection *will*, however, create temporary `HSTRING`s when passed native AHK strings as input parameters, as is done in the call to `Uri.CreateUri` above. However, if you're going to use the same string repeatedly, you can improve performance by creating your own `HSTRING` and passing the handle to these methods instead:

```autohotkey
url := HSTRING.Create("https://www.autohotkey.com")
loop (100) {
    MyMethod(Uri.CreateUri(url))
}
```

Further reading: [C++/WinRT: Working with Strings | Kenny Kerr](https://kennykerrca.wordpress.com/2018/02/28/cppwinrt-strings/) (Kenny Kerr's blog on C++/WinRT is excellent and I cannot recommend it enough)

### Parameterized Types (Generics)

TODO

All primitives passed to generic methods are boxed in `IPropertyValue` objects.

> [!NOTE]
> Most of the quality-of-life features that the projection provides, like automatic string marshalling, will not work for methods of parameterized types. This is because we cannot know at generation time what the type of the argument will be, and thus cannot know if the transformation is safe.

### Method Overloads

The Windows Runtime [supports method overloads](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#method-overloading), however, AutoHotkey does not. Instead, the generator uses the unique name provided by the metadata to distinguish between overloaded methods. For example, `Uri` has both a `CreateUri` and `CreateWithRelativeUri` method.

Additionally, because `__New` is also used to marshal pointers, class activation via `Call` is only supported for classes with argumentless constructors. Classes whose constructors take arguments have their constructors projected as static methods.

### I'm a nerd: what is a WinRT class, really?

I'm glad you asked!

The Windows Runtime is fundamentally just COM with some extra guarantees. A [class](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#runtime-classes) is really just a contract that Microsoft makes with us about which `QueryInterface` calls are guaranteed to succeed when. At the ABI level, they don't actually exist.

A WinRT class is really just a COM interface extending `IInspectable`. It has a default interface, usually named `IClass` (e.g. the default interface for `Uri` is `IUri`), and *requires* some number of other interfaces. All it means for a class to require an interface is that querying it for said interface is guaranteed to succeed. Since `Uri` requires `IStringable`, we can query for `IStringable` with reckless abandon.

Thus *calling* a WinRT method, conceptually, means querying it for the COM interface on which that method is defined, then calling that method on the interface. (The projection caches the results of these initial `QueryInterface` calls for performance.)