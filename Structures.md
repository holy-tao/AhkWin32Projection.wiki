All structs are represented with proxy objects extending [`Win32Struct`](./Win32Struct.ahk). The base class provides utilities for initializing structs, cloning, copying, and comparing memory blocks. Struct proxy objects have properties whose getters and setters invoke [`NumGet`](https://www.autohotkey.com/docs/v2/lib/NumGet.htm) and [`NumPut`](https://www.autohotkey.com/docs/v2/lib/NumPut.htm) (or occasionally [StrGet](https://www.autohotkey.com/docs/v2/lib/StrGet.htm) / [StrPut](https://www.autohotkey.com/docs/v2/lib/StrPut.htm)):
```autohotkey v2
cchTextMax {
    get => NumGet(this, 24, "int")
    set => NumPut("int", value, this, 24)
}
```

Embedded structs are not flattened (though unions are). For example, to get the handle of the window for which a [`NMHDDISPINFOW`](./Windows/Win32/UI/Controls/NMHDDISPINFOW.ahk) message was dispatched, you simply access its `hdr` property:
```autohotkey v2
hwnd := dispInfo.hdr.hwndFrom
``` 

Struct proxies are [buffer-like](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like), so you can use them anywhere you would use a native Buffer. You can also access the `ptr` property directly. Unlike native AutoHotkey Buffers, struct proxies cannot be moved or resized.

> [!IMPORTANT]
> `Win32Struct` AutoHotkey objects are _proxy objects_ representing a "physical" struct somewhere in memory. The actual objects simply hold pointers to memory which may or may not be valid. It is perfectly legal to create multiple proxies for the same block of memory, but this is wasteful and can lead to somewhat confusing behavior:
> ```autohotkey
> header1 := NMHDR(lParam)
> header2 := NMHDR(lParam)
>
> MsgBox(header1 == header2)                    ; False - these are two objects pointing to the same address
> MsgBox(header1.ptr == header2.ptr)            ; True
> MsgBox(header1.MemoryEquals(header2)          ; Also true
> MsgBox(header1.Clone().ptr == header2.ptr)    ; False - Clone() copies the memory into a new Buffer
> MsgBox(header1.Clone().MemoryEquals(header2)  ; True - the memory blocks are identical, just at different locations 
> ```
> To determine if two proxy objects point to the same location in memory, compare their `ptr` properties. To determine if their underlying memory blocks are equal, use the `MemoryEquals()` method.

Support for [AHK V2.1 Structures](https://www.autohotkey.com/boards/viewtopic.php?f=37&t=136827) is forthcoming, but I will prioritize the current stable release. (2.1 support will also include reorganizing the generated scripts into [modules](https://www.autohotkey.com/boards/viewtopic.php?f=37&t=130056).

### Creating Structs
The `Win32Struct.__New` takes a pointer as its only argument. If that pointer is 0, a new [`Buffer`](https://www.autohotkey.com/docs/v2/lib/Buffer.htm) is created to serve as the object's backing memory. This buffer is always cleared; every member of a new struct starts as 0 / `NULL`. If the pointer is not zero, the pointer is taken to be a pointer to the start of the struct proxy's memory block. Thus all you need to create a struct proxy is its pointer, as with the font enumeration example above:
```autohotkey v2
logfont := LOGFONTW(lpelfe)     ;Create a LOGFONTW struct at the pointer lpelfe
logfont := LOGFONTW()           ;Create a new LOGFONTW struct backed by a Buffer
```

> [!CAUTION]
> When a proxy object is created at an existing memory location, the script has no way to know whether or not the underlying memory is valid. You can easily cause fatal errors by keeping references to proxies after their underlying memory has been freed, or by creating proxies at invalid memory locations.
> 
> You can use `Win32Struct.Clone()` to create a clone of a struct backed by a `Buffer` if you need to hold on to struct values after the struct is freed.

You can also initialize new structs using object literals. This works with embedded structures and array members as well. This method copies properties from the object literal into the struct member of the same name.
```autohotkey v2
Wp := WINDOWPLACEMENT({
	length: WINDOWPLACEMENT.sizeof
	showCmd: 1,
	rcNormalPosition: {	  ; An embedded RECT structure
		top: 0,
		bottom: 100,
		left: 0,
		right: 100
	}
})
```
Struct members not present in the object literal remain at their default values (0 / NULL). In the above example ([`WINDOWPLACEMENT`](./Windows/Win32/UI/WindowsAndMessaging/WINDOWPLACEMENT.ahk)), the `flags`, `ptMinPosition`, and `ptMaxPosition` members are left unset and default to 0.

When initializing embedded structs or arrays, you can also provide a reference to an `Array` object or `Win32Struct` proxy object of the same type as the embedded struct. It is marginally faster to set the struct members manually, as doing so does not require the creation or disposal of a temporary object nor the enumeration of its properties.

### Arrays
Arrays in struct proxies are themselves proxy objects extending [`Win32FixedArray`](./Win32FixedArray.ahk). These are typed, fixed-length arrays. The class mimics the applicable functionality of `Array`, allowing enumeration and access via [`__Item`](https://www.autohotkey.com/docs/v2/Objects.htm#__Item).

To create resizeable arrays in script-managed memory, use [`CStyleArray`](./CStyleArray.ahk) objects. 

#### String Members
In cases where it is clear that an array is in fact a string (arrays of `char` or `tchar` elements, for example), properties are generated using `StrPut` and `StrGet`. In this case, assign strings to the properties directly:
```autohotkey v2
lpLogFont := LOGFONTW()
lpLogFont.lfFaceName := "Papyrus"
```
String property getters and setters handle [string encoding](https://www.autohotkey.com/docs/v2/Concepts.htm#string-encoding) automatically. Note that unlike with generated methods, it is not yet possible to pass string pointers to string property getters.

### Handles
Handles like `HINSTANCE`, when detected in the metadata, are wrapped in the [`Win32Handle`](./Win32Handle.ahk) type. `Win32Handle` instances are structs with one pointer-sized member. Handles that are owned by the script are freed automatically when they [fall out of scope](https://www.autohotkey.com/docs/v2/Objects.htm#Refs) in your script.

APIs which return handles will automatically wrap their return values in the appropriate `Win32Handle` derivative type. APIs that accept handles as parameters will automatically unwrap handles when passed them. You can access the underlying value of the handle with the `value` property.

#### Handle Ownership
Handles created by your scripts via `__New` are automatically owned by your script. Similarly, handles in structs created by your script are automatically owned by your script. Most handles returned from APIs are also owned by your script, but this is not guaranteed.

> [!CAUTION]
> You should not manually change a handle's ownership, as this can cause memory leaks. If an API generates an owned handle when it should be unowned, or vice versa, please write an [issue](https://github.com/holy-tao/AhkWin32Projection/issues).

Cloning an owned handle transfers ownership from the owned handle to the new clone. Like with embedded structs, this can be used to extract handle values from memory which would otherwise be freed. Cloning an unowned handle is an error.


### Other Notes
-  Function pointers and "pseudo-primitive" structs like `CHAR` and `HWND` (also known as NativeTypedefs; these are wrapper structs with a single member) have no special handling in generated struct proxies, and are exposed as pure Integers.
  - Use [`CallbackCreate`](https://www.autohotkey.com/docs/v2/lib/CallbackCreate.htm) to create function pointers
- [Unions](https://www.w3schools.com/c/c_unions.php), unlike embedded structs, are flattened. Struct proxies that contain union types will have multiple members at the same offset; in this case, only one can be valid at a time.
- When struct members have conflicting names, the second member has a number appended to it. Type names are not otherwise changed.
  - For example, [`YxyCOLOR`](./Windows/Win32/UI/ColorSystem/YxyCOLOR.ahk) has a member `Y` (uppercase) and `y` (lowercase):
      ```c++
      struct YxyCOLOR {
          WORD Y;
          WORD x;
          WORD y;
       };
      ```
    Because AutoHotkey is [case-insensitive](https://www.autohotkey.com/docs/v2/Concepts.htm#names), `y` (lowercase) is emitted as `y1` to avoid duplicate declaration errors. This can also happen with structs where more than one of the same union is embedded in a struct.
 - In many cases, if a struct contains a `cbSize` member whose size must always be the size of the struct, (e.g. [`GUITHREADINFO`](./Windows/Win32/UI/WindowsAndMessaging/GUITHREADINFO.ahk), that member is set automatically in the proxy object's [`__New`](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete) method. This is only true for `cbSize` members, note that there are some more obscure cases where a similar size member is not set automatically.
