Native AutoHotkey COM Interop only works with interfaces extending `IDispatch`. The COM bindings will allow you to work with COM interfaces that don't support it.

> [!TIP]
> Using generated bindings for COM interfaces is ***not easier*** than using native AutoHotkey COM interop. If the object you want to work with supports `IDispatch`, you should use a native [`ComObject`](https://www.autohotkey.com/docs/v2/lib/ComObject.htm). It is also possible to mix the two approaches, using native COM interop where possible and projected interfaces where not.

While it is possible to use the bindings for COM objects that _do_ support `IDispatch`, I recommend against doing so, as it will require, among other things, manually creating `VARIANT` structures and types and manually handling reference counts. `ComObject` also provides quality-of-life utilities that the bindings don't (yet), like iterators for iterable properties, the ability to use property getters and setters for applicable COM object properties, and automatic reference counting.

COM interface proxies all extend the class `Win32ComInterface`. Interfaces that derive from other interfaces extend those interfaces (thus nearly all COM interface proxies extend `IUnkown`). They are instantiated using a pointer to the beginning of the interface's virtual function table, that is, the beginning of the `IUnknown` interface:

```autohotkey
xmlReader := IXmlReader(pUnk)
```

Every interface proxy has an `IID` property which returns a `Guid` containing its interface identifier. Interface proxies _may_ also contain a `CLSID` property containing a `Guid` containing the ID of the class which implements the interface (because AHK has no concept of interfaces and the metadata contains no other information on the class structs, the classes are not emitted and their IDs are placed on the interfaces they implement).

### Creating COM Objects

Creating a COM object with the Win32 bindings requires a pointer to its virtual function table. In most cases, you can use [`ComObject`](https://www.autohotkey.com/docs/v2/lib/ComObject.htm) with the IID for `IUnknown` to obtain this pointer; many functions also return pointers to interfaces. Note that the `CLSID` and `IID` properties of interfaces return pointers to structures, they must be converted to strings when using `ComObject` to obtain interface pointers.
```autohotkey
#Include <Win32Projection/Windows/Win32/Networking/WinHttp/IWinHttpRequest>

pUnk := ComObject(String(IWinHttpRequest.CLSID), String(IUnknown.IID)).ptr
httpRequest := IWinHttpRequest(pUnk)
```

You can also call `CoCreateInstance` directly. This approach theoretically has less overhead (as the system doesn't need to convert strings to Guids and back), but in benchmarking yields no real performance benefits:
```autohotkey
#Include <Win32Projection/Windows/Win32/System/Com/Apis>
#Include <Win32Projection/Windows/Win32/System/Com/CLSCTX>
#Include <Win32Projection/Windows/Win32/Networking/WinHttp/IWinHttpRequest>

pUnk := Com.CoCreateInstance(IWinHttpRequest.CLSID, 0, CLSCTX.CLSCTX_INPROC_SERVER, IUnknown.IID)
httpRequest := IWinHttpRequest(pUnk)
```

You'll note that not all interfaces have assosciated classes. Such interfaces cannot be created with `ComObject` or `CoCreateInstance`. In this case, the interface pointer must be obtained by calling some factory function. For example, [`IXmlReader`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Windows/Win32/Data/Xml/XmlLite/IXmlReader.ahk) interfaces are obtained by calling [`CreateXmlReader`](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms752822(v=vs.85)).

### COM Object Lifetimes

COM objects created by Win32 API calls are created in the address space of the dll where the function resides. As such, if you allow `DllCall` to automatically unload the dll after the function returns, any returned COM pointers will also be invalidated, and using them will result in access violations. To prevent this, you must [load the dll explicitly](https://www.autohotkey.com/docs/v2/lib/DllCall.htm#load) or use [`#DllLoad`](https://www.autohotkey.com/docs/v2/lib/_DllLoad.htm).

> [!CAUTION]
> A COM object's dll must remain loaded for the ***entirety of the object's lifetime***. If the dll is unloaded before the object, the object will be invalidated, and future calls to its methods (including the `Release()` when the proxy is disposed of) will cause access violations, crashing your program.

### Casting

You can "cast" a COM interface (or Windows Runtime class) to another interface using `As`:

```autohotkey
unk := myInterface.As(IUnknown)
```

This method takes a projection interface or WinRT class wrapper type and attempts to query the current type for its `IID`. If this fails, a `TypeError` is thrown, otherwise, the pointer is wrapped with the appropriate object and returned to the caller.

### Working with COM Interfaces

#### Reference Counting
COM interface proxies will call [`Release`](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-release) when they are disposed of in [`__Delete`](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete). In most cases you do not need to care about this behavior; because `QueryInterface` calls [`AddRef`](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-addref) when it succeeds, the proxy simply releases this reference when it is deleted. However, if you copy an interface, you will need to manually increment the reference counter to avoid double-free problems.

See also [Rules for Managing Reference Counts - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/com/rules-for-managing-reference-counts)

#### Variants

Native AutoHotkey COM interop uses the [`ComValue`](https://www.autohotkey.com/docs/v2/lib/ComValue.htm). This class is not suitable for our purposes though, because `ComValue` instances do not expose a `ptr` property (with a [few exceptions](https://www.autohotkey.com/docs/v2/lib/ComValue.htm#Ptr)). To use variants, we will need to create [`VARIANT` structures](https://learn.microsoft.com/en-us/windows/win32/winauto/variant-structure) ourselves.

The `VARIANT` structure is a union containing a `vt` member indicating its field and one other member containing the actual data. Values for this field can be found in the `VARENUM` enum. Depending on the value of `vt`, you will need to set one of the `*Val` members. Note also that COM sometimes uses different standards for "primitive" values than other systems. For example, a COM Boolean false is -1, and true is 1 ([more information](https://devblogs.microsoft.com/oldnewthing/20041222-00/?p=36923)):

```autohotkey
#Include <Win32Projection/Windows/Win32/System/Variant/VARIANT>
#Include <Win32Projection/Windows/Win32/System/Variant/VARENUM>

vFalse := VARIANT({vt: VARENUM.VT_BOOL, boolVal: Foundation.VARIANT_FALSE})
```

#### Strings

Interface methods which take strings will automatically convert them to `BSTR` or `PWSTR` types if passed string literals or raw strings. When working with `BSTR` instances, make a note of the expected type of the parameter. If the parameter expects the `BSTR` value, you must pass `BSTR.Value` (or a literal, where the conversion is done for you), if it expects a _pointer_ to a `BSTR`, you must create the `BSTR` handle before calling the method.
