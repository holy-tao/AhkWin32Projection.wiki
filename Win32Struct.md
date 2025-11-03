# Win32Struct
[`Any`](https://www.autohotkey.com/docs/v2/lib/Any.htm) > [`Object`](https://www.autohotkey.com/docs/v2/lib/Object.htm) > [`Win32Struct`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Win32Struct.ahk)

`Win32Struct` is the base class from which all struct proxy objects derive. `Win32Struct` objects are proxies for "physical" structs located elsewhere on the heap.  Instances of this class should never be created directly, instead, instantiate an instance of a specific proxy.

> [!CAUTION]
> It is possible for multiple proxy objects can point to the same struct in memory, or for a proxy to point to invalid memory. This library does **not** improve memory safety at all, if anything, it makes it easier to cause MemoryErrors. Care must be taken to prevent access violations.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Instance Methods](#instance-methods)
  - [\_\_New](#__new)
  - [Clone](#clone)
  - [CopyTo](#copyto)
  - [MemoryEquals](#memoryequals)
  - [Fill / Clear](#fill--clear)
  - [ToString](#tostring)
  - [ToHexString](#tohexstring)
  - [HexDump](#hexdump)
- [Instance Properties](#instance-properties)
  - [ptr](#ptr-1)
  - [size](#size)
  - [owned](#owned)
- [Static Methods](#static-methods)
  - [ResolveToPtr](#resolvetoptr)
- [Static Properties](#static-properties)
  - [sizeof](#sizeof)
  - [packingSize](#packingsize)
  - [packedSize](#packedsize)

## Instance Methods

### [__New](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete)

Initializes a new `Win32Struct` object. You should not create `Win32Struct` objects directly, but instead create instances of classes that derive from it.

```autohotkey v2
win32StructObj := Win32Struct([ptr := 0])
```

#### ptr
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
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
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm) | [Buffer-Like Object](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like)
>
> The destination to copy memory to. This can be either a naked pointer, or a buffer-like object (any object with a `ptr` and `size` property, including a buffer). If `target` is a bufer-like object and it is too small to fit the entirety of struct, the struct is truncated. If `target` is a naked pointer, the entire struct is copied to it.

---

### MemoryEquals
Compares the struct's memory block to another block of memory. See also [`RtlCompareMemory`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-rtlcomparememory).

``` autohotkey v2
memoryEqual := win32StructObj.MemoryEquals(other, [&matchingBytes])
```

#### Other
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm) | [Buffer-Like Object](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like)
>
> The memory block to compare the struct to. If this is a buffer-like object, the sizes must match, otherwise, the length of `other` is assumed to be the length of the struct proxy on which the method is called.

#### &matchingBytes
> Type: [VarRef](https://www.autohotkey.com/docs/v2/Concepts.htm#variable-references)\<Integer\>
>
> An optional output variable in which to store the number of bytes between the struct and `other` that match up until the first difference. If `other` is buffer-like and its size differs from the current struct's, this value is not modified.

#### Return Value
> Type: [Boolean](https://www.autohotkey.com/docs/v2/Concepts.htm#boolean)
>
> This method returns 1 if the memory blocks are equal and 0 if they are not.

---

### Fill / Clear

Fills the structure with a value. `Clear()` is equivalent to `Fill(0)`.

```autohotkey v2
win32StructObj.Fill(byte)
win32StructObj.Clear()
```

#### byte
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
>
> The byte to fill the struct with. If the number supplied fits into more than one byte, the lowest-order byte is used. The valid range is 0 - 255, or `0x00` to `0xFF` in hex.

---

### ToString

Returns a string containing the struct's type, size, and location. See also [`String()`](https://www.autohotkey.com/docs/v2/lib/String.htm).

```autohotkey v2
myString := win32StructObj.ToString()
myString := String(win32StructObj)
```

#### Return Value
> Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
>
> A string in the format "STRUCTNAME <SIZE bytes at LOCATION>"

---

### ToHexString

Returns an unformatted string containing the contents of the struct in hex.

```autohotkey v2
hexString := win32StructObj.ToHexString()
```

For a much more readable hex representation, use [`HexDump`](#hexdump).

#### Return Value
> Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
>
> An unformatted hex string representing the contents of the struct

---

### HexDump

Returns a formatted string containing the contents of the struct in hex, as well as an ASCII representation of its values.

```autohotkey v2
hexDump := win32StructObj.HexDump()
```

A hex dump looks something like this (this is a [`CHOOSECOLORW`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Windows/Win32/UI/Controls/Dialogs/CHOOSECOLORW.ahk) struct):
``` plaintext
48 00 00 00 00 00 00 00  F8 02 05 00 00 00 00 00  |H...............|
00 00 00 00 00 00 00 00  F9 F9 F9 00 00 00 00 00  |................|
90 40 92 00 00 00 00 00  81 00 00 00 00 00 00 00  |.@..............|
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00 00 00 00 00 00 00 00  -- -- -- -- -- -- -- --  |........        |
```

#### Return Value
> Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
>
> A formatted hex dump representing the contents of the struct

## Instance Properties

### ptr
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

The struct's current memory address. If the struct is backed by a Buffer, this is the buffer's [ptr](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#Ptr) property, otherwise, it is the value passed to the struct's `__New` method. Note that unlike native AutoHotkey buffers, `Win32Struct` objects cannot be moved or resized

---

### size
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

The size of the proxy's struct in bytes.

---

### owned
Type: [Boolean](https://www.autohotkey.com/docs/v2/Concepts.htm#boolean)

Whether or not this struct is "owned" by the script. Ownership determines whether or not the script is responsible for freeing struct. Ownership is inherited by any handles in the struct, but has no effect on the structure itself. Structs created by the user are owned, structs created by the OS are not.

## Static Methods

### ResolveToPtr

Takes in a pointer or buffer-like object and retrieves its pointer and optionally its size. This method also strictly validates the types of these properties.

```autohotkey v2
pointer := Win32Struct.ResolveToPtr(ptrOrBufferLike, [&size := 0])
```

This method throws a [`TypeError`](https://www.autohotkey.com/docs/v2/lib/Error.htm#TypeError) if:
* `ptrOrBufferLike` is not an Integer or buffer-like object
* `ptrOrBufferLike`'s `ptr` property or `size` property is not a pure Integer

#### ptrOrBufferLike
> Type: Integer | [Buffer-Like Object](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like)
>
> The object to resolve. If this is an Object, it is checked for Integer `ptr` and `size` properties. If it is an integer, it is returned as-is.

#### &size
> Type: VarRef<Integer>
>
> An optional output variable in which to store the size of the input object, if it is a buffer-like object. If not, this value is unchanged.

#### Return Value
> Type: Integer
>
> This method returns the resolved pointer.

## Static Properties

### sizeof
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

The size of the struct in bytes

---

### packingSize
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

The byte-boundary upon which the struct must align for packing purposes.

---

### packedSize
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

The actual amount of memory that the struct takes up, including padding to account for its [packing size](#packingSize). For example, on a 64-bit system, the following struct would have a packing size of 8, as the example pointer must align on an 8-byte boundary:
```c++
typedef struct EXAMPLE {
    void* examplePtr;
    int exampleInt;
} EXAMPLE;
```
But the size of all of its members is 12 bytes. From this, we get the following size values:
- `sizeof`: 12
- `packingSize`: 8
- `packedSize`: 16