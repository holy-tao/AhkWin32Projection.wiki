# CStyleArrayList
[`Any`](https://www.autohotkey.com/docs/v2/lib/Any.htm) > [`Object`](https://www.autohotkey.com/docs/v2/lib/Object.htm) > [`Win32Struct`](https://github.com/holy-tao/AhkWin32Projection/blob/main/Win32Struct.ahk) > [`CStyleArrayList`](https://github.com/holy-tao/AhkWin32Projection/blob/main/CStyleArrayList.ahk)

`CStyleArrayList` allows you to create arrays of primitives or structures in a c-compliant way using idomatic AutoHotkey syntax. That is; a C-style array is a series of typed entries laid out sequentially in memory. A `CStyleArrayList` is backed by a [`Buffer`](https://www.autohotkey.com/docs/v2/lib/Buffer.htm) under the hood, and will grow it dynamically to fit the required number of items.

`CStyleArrayList` conforms to the documented behavior of the native AutoHotkey [`Array`](https://www.autohotkey.com/docs/v2/lib/Array.htm), with the following exceptions:
- [`__New`](#__new) requires type information about the array
- There is no concept of an "unset" array index; the memory exists. Thus, an item cannot be [deleted](https://www.autohotkey.com/docs/v2/lib/Array.htm#Delete), though you may set it to an arbitrary "null" value if you wish.
- Because indices cannot be unset, a `CStyleArrayList` has no [default value](https://www.autohotkey.com/docs/v2/lib/Array.htm#Default). _Uninitialized_ elements have arbitrary values.

> [!NOTE]
> Like AutoHotkey's native Array, `CStyleArrayList` uses 1-based indexing; indexes are adjusted internally. So in an array of structures, the `ptr` of the structure at index 1 is equal to the `ptr` of the array itself.

`CStyleArrayList` instances can contain either primitive numbers...
```autohotkey
; An array of signed integers
numberArrayList := CStyleArrayList(Primitive, "int", 0)
Loop(10) {
  numberArrayList[A_Index] := A_Index
}
```
...or structures. Note that when creating arrays of structures, the _value_ of the struct is copied to the array's backing memory, but the proxy object is unchanged.
```autohotkey
; An array of POINT structures
structArrayList := CStyleArrayList(POINT, 0)
Loop(10) {
  numberArrayList[A_Index] := POINT({x: A_Index, y: A_Index})
}
```

`CStyleArrayList` instances are [buffer-like](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#like) and can be passed directly to [`DllCall`](https://www.autohotkey.com/docs/v2/lib/DllCall.htm)s or generated binding methods with no modification. Note however that because of the ArrayList implementation, the [`size`](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#Size) of the underlying buffer has little relationship to the number of elements in the array. Many APIs include an argument specifying the number of elements in an array, but for those that do not, you may need to copy the underlying memory into a temporary buffer to avoid passing uninitialized values.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Instance Methods](#instance-methods)
  - [\_\_New](#__new)
  - [Push](#push)
  - [Pop](#pop)
  - [InsertAt](#insertat)
  - [RemoveAt](#removeat)
  - [Get](#get)
  - [Set](#set)
  - [Has](#has)
  - [ToString](#tostring)
  - [\_\_Enum](#__enum)
- [Instance Properties](#instance-properties)
  - [\_\_Item](#__item)
  - [length](#length-1)
  - [capacity](#capacity)
  - [ptr](#ptr)
  - [size](#size)
  - [elementType](#elementtype-1)
  - [dllCallType](#dllcalltype-1)

## Instance Methods

In addition to the methods inherited from [`Win32Struct`](./Win32Struct.md), `CStylArrayList` has the following instance methods:

### [__New](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_NewDelete)
Creates and initializes a new array.
```autohotkey
arrayObj := CStyleArrayList(elementType, length)
```
```autohotkey
arrayObj := CStyleArrayList(elementType, dllCallType, length)
```

#### elementType
> Type: [Class](https://www.autohotkey.com/docs/v2/lib/Class.htm)
>
> The type of the elements of the array. The array object will use this class's `sizeof` property to determine the size in bytes of the individual elements. If this value is [`Primitive`](https://www.autohotkey.com/docs/v2/Objects.htm#primitive), `dllCallType` specifies the type of the element.
>
> If `elementType` is a Class other than `Primitive`, items retrieved from the array are marshalled as it using `elementType.Call(ptr)`, where `ptr` is a pointer to the first byte of the item. The class's [`Call`](https://www.autohotkey.com/docs/v2/lib/Object.htm#Call) method must be designed to support this. The class must also implement a `CopyTo` method that takes a pointer and copiers its logical memory to that location. All struct proxy classes included in the bindings support this.
>
> If `elementType` is `Primitive`, items are retrieved using [`NumGet`](https://www.autohotkey.com/docs/v2/lib/NumGet.htm), and their type is detremined by that function.

#### dllCallType
> Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
>
> The [`DllCall` type](https://www.autohotkey.com/docs/v2/lib/DllCall.htm#types) of the elements of the array. Required if `elementType` is `Primitive`. Otherwise, the second parameter in `__New` is assumed to be `length` (see below).

#### length
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
>
> The starting length of the array. The underlying buffer's capacity is initialized to twice this amount (or 1 if `length` is 0).
>
> Note that initializing an array does not initialize its memory, so the _values_ of the starting elements, if any, are arbitrary. You should only initialize an array with a length greater than 0 if you intend to immediately set its members.

---

### Push
Appends zero or more elements to the end of the array.

```authotkey
CStyleArrayListObj.Push([value1, value2, ..., valueN])
```

#### valueN
> Type: [elementType](#elementtype-1)
>
> Zero or more values to add to the end of the array. Values are appended in the order provided.

---

### Pop
Removes and returns the last element from the array, decrementing [length](#length-1).
```autohotkey
last := CStyleArrayListObj.Pop()
```

#### Return Value
Type: [elementType](#elementtype-1)

Returns the element that was previously last in the array.

---

### InsertAt
Inserts zero or more new elements at a specified index. Existing values at indices greater to or equal than [`index`](#index) are shifted to the right.

```autohotkey
CStyleArrayListObj.InsertAt(index, [value1, value2, ..., valueN])
```

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The 1-based index at which to insert the new values

#### valueN
> Type: [elementType](#elementtype-1)
>
> Zero or more values to add to the end of the array. Values are appended in the order provided.

---

### RemoveAt
Removes and returns the value at a the specified index. Existing values to the right of [`index`](#index-1) are shifted left.
```autohotkey
oldVal := CStyleArrayListObj.RemoveAt(index)
```

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The 1-based index from which to insert the value

---

### Get
Retrieves the value at the specified index. This is equivalent to `CStyleArrayListObj[Index]`, except that [`__Item`](#__item) is not called.

```autohotkey
item := cStyleArrayListObj.Get(index, [default])
```

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The 1-based index of the item to retrieve

#### default
> Type: [Any](https://www.autohotkey.com/docs/v2/lib/Any.htm)
>
> Ignored. Provided for conformance with the native AutoHotkey Array API.

#### Return Value
Type: [Object](https://www.autohotkey.com/docs/v2/lib/Object.htm) | [Number](https://www.autohotkey.com/docs/v2/lib/Number.htm)

This method returns the item at the specified index. The type of the item depends on [`elementType`](#elementtype-1).

---

### Set
Sets the value at a given index.

```autohotkey
cStyleArrayListObj.Set(index, value)
```

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The 1-based index of the item to set

#### value
> Type: [Object](https://www.autohotkey.com/docs/v2/lib/Object.htm) | [Number](https://www.autohotkey.com/docs/v2/lib/Number.htm)
>
> The value to set. The type of `value` depends on [`elementType`](#elementtype-1).

---

### Has
Determines whether or not the given index is valid.

```autohotkey
indexIsValid := CStyleArrayListObj.Has(index)
```

This method is provided largely for conformance to the native Array API. Native AutoHotkey arrays can be sparse, so items can be unset. However, this is not the case for C-style arrays, as an index is a pointer into a region of memory that always has _some_ value.

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The 1-based index to check

---

### ToString
Returns a string representation of the array.

```autohotkey
arrayStr := cStyleArrayListObj.ToString()
arrayStr := String(cStyleArrayListObj)
```

#### Return Value
Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)

The return value is a string representation of the array. If the [`elementType`](#elementtype-1) is `Primitive`, this includes the actual values of the array:
```text
[1, 2, 3, 4, 5]
```

If `elementType` is not `Primitive`, the returned string indicates the type of the elements and the length of the array.

---

### [__Enum](https://www.autohotkey.com/docs/v2/Objects.htm#__Enum)
Enumerates array elements.

```autohotkey
for(value in cStyleArrayObj) { ... }
for(index, value in cStyleArrayObj) { ... }
```

Returns a new [enumerator](https://www.autohotkey.com/docs/v2/lib/Enumerator.htm). This method is typically not called directly. Instead, the array object is passed directly to a [for-loop](https://www.autohotkey.com/docs/v2/lib/For.htm), which calls `__Enum` once and then calls the enumerator once for each iteration of the loop. Each call to the enumerator returns the next array element. The for-loop's variables correspond to the enumerator's parameters, which are:

#### index
> Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
> 
> The array index, typically the same as [`A_Index`](https://www.autohotkey.com/docs/v2/Variables.htm#Index). This is present only in the two-parameter mode.

#### value
> Type: [Object](https://www.autohotkey.com/docs/v2/lib/Object.htm) | [Number](https://www.autohotkey.com/docs/v2/lib/Number.htm)
>
> The value. The type of `value` depends on [`elementType`](#elementtype-1)

---

## Instance Properties

In addition to the properties inherited from [`Win32Struct`](./Win32Struct.md), `CStylArrayList` has the following instance properties:

### [__Item](https://www.autohotkey.com/docs/v2/Objects.htm#__Item)
Type: [Object](https://www.autohotkey.com/docs/v2/lib/Object.htm) | [Number](https://www.autohotkey.com/docs/v2/lib/Number.htm)

```autohotkey
cStyleArrayObj[index] := value
value := cStyleArrayObj[index]
```

Gets or sets an item in the array. Internally, `__Item` simply calls [`Get`](#get) and [`Set`](#set). The type of the returned or supplied value depends on [`elementType`](#elementtype-1).

---

### length
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

```autohotkey
arrLen := CStyleArrayListObj.length
CStyleArrayListObj.length := arrLen
```

Gets or sets the length of the array.

#### Remarks
Increasing the length of an array may cause its underlying buffer to be resized. This may move the array's data in physical memory. While this process is transparent to AutoHotkey code, if another process is relying on the array, its pointer must also be updated. 

Decreasing the length of an array has no effect on the underlying buffer; that is, items at indices the array's length are unchanged. Decreasing an array's length will _not_ cause the underlying buffer to be resized; it can only ever grow.

---

### capacity
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)
```autohotkey
arrCapacity := CStyleArrayListObj.capacity
```

Retrieves the capacity of the array. The capacity of the array is the number of elements it can store before it must resize.

---

### ptr
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

```autohotkey
arrPtr := CStyleArrayListObj.ptr
```

Retrieves the [pointer](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#Ptr) to the array's underlying buffer.

---

### size
Type: [Integer](https://www.autohotkey.com/docs/v2/lib/Integer.htm)

```autohotkey
arrSize := CStyleArrayListObj.size
```

Retrieves the [size](https://www.autohotkey.com/docs/v2/lib/Buffer.htm#Size) of the array's underlying buffer in bytes. Note that unlike the `ptr` property in `Buffer`, this value is read-only.

---

### elementType
Type: [Class](https://www.autohotkey.com/docs/v2/lib/Class.htm)

```autohotkey
arrElementType := CStyleArrayListObj.elementType
```

Retrieves the type of the elements in the array. If this is `Primitive`, consult [`dllCallType`](#dllcalltype-1) for the type of the elements.

#### Remarks
The types of the elements in the array depend on [`elementType`](#elementtype-1) and [`dllCallType`](#dllcalltype-1). If their values indicate that the array is an array of structures, a new object of type `elementType` is created by calling `elementType.Call` with a pointer to the item as the only parameter, and that value is returned. If `elementType` is [`Primitive`](https://www.autohotkey.com/docs/v2/Objects.htm#primitive), the return value is the value returned by calling [`NumGet(elementPtr, dllCallType)`](https://www.autohotkey.com/docs/v2/lib/NumGet.htm).

---

### dllCallType
Type: [String](https://www.autohotkey.com/docs/v2/lib/String.htm)
```autohotkey
arrDllCallType := CStyleArrayListObj.dllCallType
```

Retrieves the [`DllCall` type](https://www.autohotkey.com/docs/v2/lib/DllCall.htm#types) of the elements of the array. If [`elementType`](#elementtype-1) is not `Primitive`, this is an empty string.