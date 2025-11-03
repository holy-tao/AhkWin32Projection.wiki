# Guid
[`Any`](https://www.autohotkey.com/docs/v2/lib/Any.htm) > [`Object`](https://www.autohotkey.com/docs/v2/lib/Object.htm) > [`Win32Struct`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Win32Struct.ahk) > [`Guid`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Guid.ahk)

A proxy object for a GUID struct. A GUID is a **G**lobally **U**nique **ID**entifier for some resource. This is a funamental type in Windows and doesn't  appear in the Win32 metadata.

```c++
typedef struct _GUID {
  unsigned long  Data1;
  unsigned short Data2;
  unsigned short Data3;
  unsigned char  Data4[8];
} GUID;
```

When working with AutoHotkey COM interop, it's generally enough to use a string repesentation. However, most Win32 APIs expect a binary representation or pointer to one, which this class exists to provide. The `Guid` proxy does not provide direct access to the members of the structure. You should never need this access.

> [!TIP]
> If you are going to be working a lot with GUIDs, you may want to [load](https://www.autohotkey.com/docs/v2/lib/_DllLoad.htm) `ole32.dll` explicitly for [performance reasons](https://www.autohotkey.com/docs/v2/lib/DllCall.htm#load). Most of `Guid`'s methods ultimately invoke `DllCall`.

See also: [GUID - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/guiddef/ns-guiddef-guid)

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Static Methods](#static-methods)
  - [Create](#create)
- [Instance Methods](#instance-methods)
  - [\_\_New](#__new)
  - [Equals](#equals)
  - [ToString](#tostring)
- [Instance Properties](#instance-properties)

## Static Methods

### Create
Creates a new unique identifier. 

```autohotkey
guidObj := Guid.Create()
```

#### Return Value
Type: Guid

This method returns the newly created `Guid` proxy.

#### Remarks
To a very high degree of certainty, this function returns a unique value – no other invocation, on the same or any other system (networked or not), should return the same value.

Internally, this method calls [`CoCreateGuid`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-cocreateguid).

---

## Instance Methods

In addition to the methods inherited from [`Win32Struct`](./Win32Struct.md), `Guid` has the following instance methods:

### [__New](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete)
Initializes a new Guid proxy.

```autohotkey
guidObj := Guid(ptrOrGuidString)
```

#### ptrOrGuidString
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm) | [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
>
> One of the following values:
> - A pointer to a Guid structure in memory at which to initialize the proxy
> - 0, to initialize a new, empty proxy
> - A string representation of a Guid in the format `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`
> 
> If passed 0 or a Guid string, the proxy is backed by a new Buffer. If passed a String, the method creates the Guid using [`CLSIDFromString`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-clsidfromstring).

---

### Equals
Checks whether two Guids are equal.

```autohotkey
guidsEqual := guidObj.Equals(other)
```

#### other
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm) | Guid
>
> A Guid structure or pointer to one. If this is a raw pointer, `Equals` is equvalent to [`Win32Struct.MemoryEquals(other)`](./Win32Struct.md#memoryequals), but if `other` is an object, `Equals` will type check it.

#### Return Value
Type: [Boolean](https://www.autohotkey.com/docs/v2/Concepts.htm#boolean)

This method returns 1 if the structs are equal, 0 otherwise.

---

### ToString 
Returns a string representation of the Guid in the format `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`. This allows you to use a Guid proxy for both Win32 APIs and native AutoHotkey COM Interop.

```autohotkey
guidStr := guidObj.ToString()
guidStr := String(guidObj)
```

#### Return Value
Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)

A string representation of the guid in the format `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`.

---

## Instance Properties

`Guid` has no instance properties other than those inherited from [`Win32Struct`](./Win32Struct.md).
