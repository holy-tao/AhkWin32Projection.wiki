# Win32Struct
[`Any`](https://www.autohotkey.com/docs/v2/lib/Any.htm) > [`Object`](https://www.autohotkey.com/docs/v2/lib/Object.htm) > [`Win32Struct`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Win32Struct.ahk)

`Win32Struct` is the base class from which all struct proxy objects derive. `Win32Struct` objects are proxies for "physical" structs located elsewhere on the heap.  Instances of this class should never be created directly, instead, instantiate an instance of a specific proxy.

> [!CAUTION]
> It is possible for multiple proxy objects can point to the same struct in memory, or for a proxy to point to invalid memory. This library does **not** improve memory safety at all, if anything, it makes it easier to cause MemoryErrors. Care must be taken to prevent access violations.

## Instance Methods

### [__New](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete)

Initializes a new `Win32Struct` object. You should not create `Win32Struct` objects directly, but instead create instances of classes that derive from it.

```autohotkey v2
win32StructObj := Win32Struct([ptr := 0])
```

#### ptr
>Type: Integer
>
> The memory address at which to initialize the struct. If this is 0, a new [`Buffer`](https://www.autohotkey.com/docs/v2/lib/Buffer.htm) is created as the proxy's backing memory store, and the proxy's `ptr` property is equal to the buffer's `ptr` property.
>
> The size of a `Win32Struct` object is by default 0, but is overridden by classes extending it using the `sizeof` property.

---

### [Clone](https://www.autohotkey.com/docs/v2/lib/Object.htm#Clone)
Creates a copy of the struct in a new `Buffer`.

```autohotkey v2
clone := win32StructObj.Clone()
```

This can be used to extract structs created externally which would otherwise be overwritten or freed. For example, when calling [`EnumFontFamiliesExW`](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-enumfontfamiliesexw), an application-provided callback is run with a pointer to a structure which is overwritten after the callback returns. If we want to save the whole struct for later, we can save it off using `Clone`:

```autohotkey v2
foundFont := ""
EnumFontFamExProc(lpelfe, lpntme, fontType, lparam){
    enumFont := LOGFONTW(lpelfe)
    if(enumFont.lfFaceName == "Consolas"){
        foundFont := enumFont.Clone()
        return 0
    }

    return 1
}
```

#### Return Value
> Type: Win32Struct
>
> This method returns the newly created struct proxy.

---

### CopyTo
Copies the struct's memory to another location. The two memory blocks cannot overlap.

```autohotkey v2
win32StructObj.CopyTo(target)
```

#### Target
> Type: Integer | [Buffer-Like Object](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like)
>
> The destination to copy memory to. This can be either a naked pointer, or a buffer-like object (any object with a `ptr` and `size` property, including a buffer). If `target` is a bufer-like object and it is too small to fit the entirety of struct, the struct is truncated. If `target` is a naked pointer, the entire struct is copied to it.

---

### MemoryEquals
Compares the struct's memory block to another block of memory. See also [`RtlCompareMemory`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-rtlcomparememory).

``` autohotkey v2
memoryEqual := win32StructObj.MemoryEquals(other, [&matchingBytes])
```

#### Other
> Type: Integer | [Buffer-Like Object](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like)
>
> The memory block to compare the struct to. If this is a buffer-like object, the sizes must match, otherwise, the length of `other` is assumed to be the length of the struct proxy on which the method is called.

#### &matchingBytes
> Type: [VarRef](https://www.autohotkey.com/docs/v2/Concepts.htm#variable-references)\<Integer\>
>
> An optional output variable in which to store the number of bytes between the struct and `other` that match up until the first difference. If `other` is buffer-like and its size differs from the current struct's, this value is not modified.

#### Return Value
> Type: Boolean
>
> This method returns 1 if the memory blocks are equal and 0 if they are not.