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

WinRT classes can also have static methods. These work as you'd expect:

```autohotkey
urlEscaped := Uri.EscapeComponent("fragment with spaces")
MsgBox(String(urlEscaped)) ; fragment%20with%20spaces
```

<details>
<summary>What is a WinRT class, really?</summary>

I'm glad you asked!

The Windows Runtime is fundamentally "just" COM with some extra guarantees. A [class](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#runtime-classes) is really just a contract that Microsoft makes with us about which `QueryInterface` calls are guaranteed to succeed when. At the ABI level, they don't actually exist.

A WinRT class is really just a COM interface extending [`IInspectable`](https://learn.microsoft.com/en-us/windows/win32/api/inspectable/nn-inspectable-iinspectable). It has a default interface, usually named `IClass` (e.g. the default interface for `Uri` is `IUri`), which is the "main" interface for the class, and *requires* some number of other interfaces. All it means for a class to require an interface is that querying it for said interface is guaranteed to succeed. Since `Uri` requires `IStringable`, we can query for `IStringable` with reckless abandon, and consider `IStringable`'s methods (really just the one - `ToString`) to be "instance" methods for any `Uri` objects we may create.

Thus *calling* a WinRT method, conceptually, means querying it for the COM interface on which that method is defined, then calling that method on the interface. (The projection caches the results of these initial `QueryInterface` calls for performance.) 

Language projections like this one hide the details of this process and allow users to simply call `Uri.ToString()` without worrying about which interface implements what. All of WinRT's fancy high-level concepts, from events to classes to class composition, are ultimately just guarantees or requirements about which COM interfaces an object must implement. An event handler, for example, is just a COM interface with an `Invoke` method, a property is a getter and a setter.

You can read more about classes at [MSDN](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#runtime-classes).
</details>

## Working with WinRT Classes

### Strings

You may have noticed in the `Uri` example above that we must explicitly cast `domain` to a String. This is because WinRT strings are not like AutoHotkey or Win32 string types. Windows Runtime strings are immutable, reference-counted wide (UTF-16) strings represented by the [`HSTRING`](https://learn.microsoft.com/en-us/windows/win32/winrt/hstring) handle.

In the projection, `HSTRING` handles are never read back into AutoHotkey strings implicitly. This is for performance reasons - if you were to pass a handle returned from a method *back* into WinRT method, we would be copying strings of unknowable size repeatedly for no benefit. Instead, you must explicitly call `ToString()` or use [`String`](https://www.autohotkey.com/docs/v2/lib/String.htm) in order to read the underlying string out of the `HSTRING`'s internal buffer.

The projection *will*, however, create temporary `HSTRING`s when passed native AHK strings as input parameters, as is done in the call to `Uri.CreateUri` above. However, if you're going to use the same string repeatedly, you can improve performance by creating your own `HSTRING` and passing the handle to these methods instead:

```autohotkey
url := HSTRING.Create("https://www.autohotkey.com")
loop (100) {
    MyMethod(Uri.CreateUri(url))
}
```

Note that for objects that implement [`IStringable`](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.istringable?view=winrt-26100), you'll need to call `ToString()` twice - once for `IStringable.ToString()`, and again to read the handle's internal buffer.

Further reading: [C++/WinRT: Working with Strings | Kenny Kerr](https://kennykerrca.wordpress.com/2018/02/28/cppwinrt-strings/) (Kenny Kerr's blog on C++/WinRT is excellent and I cannot recommend it enough)

### Parameterized Types (Generics)

Parameterized types - that is, generics like `IIterator<KeyValuePair<String, Object>>` - are handled transparently. Classes which return parameterized interfaces return those interfaces with their type arguments already bound. When you retrieve the `Current` property of the `IIterator` described here, it is automatically marshalled in as an `IKeyValuePair<String, Object>`.

All primitives passed to generic methods are boxed in `IPropertyValue` objects. Strings are generally passed as `HSTRING` handles.

> [!NOTE]
> Most of the quality-of-life features that the projection provides, like automatic string marshalling, will not work for methods of parameterized types. This is because we cannot know at generation time what the type of the argument will be, and thus cannot know if the transformation is safe.

Note that because parameterized types have their own IIDs (PIIDS) and the projection does not currently encode enough information to calculate these, it is not possible to query a class or interface for a parameterized interface. The generator treats these piids as generation-time constants. This means that while it is possible to call `First()` on a class that implements `IIterable`, it is not possible to cast it to an `IIterable`:

```autohotkey
iterator := iterableObj.First()                ; Succeeds
iterator := iterableObj.As(IIterable).First()  ; ENOINTERFACE
```

<details>
<summary>Parameterized  types under the hood</summary>

AutoHotkey does not support type arguments, and it barely has a type system to begin with. All type information needs to be encoded at the instance level. 

The projection handles this by using *functions* that marshal pointers as the appropriate types as the type arguments (occasionally referred to in the codebase as "marshaller binding"). For most classes this is simply the class's static `Call` method, but in some cases, it is an anonymous function. Primitives, for example, are boxed as [`IPropertyValue`](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.ipropertyvalue?view=winrt-26100) interfaces, so the projection will both marshal the interface *and* unbox the primitive value using a fat-arrow function like this:

```autohotkey
; For Int32 - IPropertyValues have many Get* methods
(ptr) => IPropertyValue(ptr).GetInt32()
```

All interfaces which have type parameters include them in their constructors *before* the pointer to marshal (thus the API for marshalling a pointer is always to simply call a function with a pointer). A simple case might look like:

```autohotkey
; WwwFormUrlDecoder.First creates an `IIterable<IWwwFormUrlDecoderEntry>`
this.__IIterable := IIterable(IWwwFormUrlDecoderEntry, outPtr)
```

But of course parameterized type parameters can *themselves* be parameterized types, which we can handle by binding a partially-bound marshaller for the whole type instead of just passing a constructor. These can be arbitrarily deep (though it's rare to go more than 3 layers in practice). For example, here's `IJsonValue` binding `KeyValuePair<String, JsonValue>`:

```autohotkey
; this.__IIterable here is of type IIterable<IKeyValuePair<String, JsonValue>>
this.__IIterable := IIterable(IKeyValuePair.Call.Bind(IKeyValuePair, (ptr) => HSTRING({ Value: ptr }), IJsonValue), outPtr)
```

Parameterized types know nothing about any of this. They simply see a variable. In `IIterable`, we can store this marshalling function...

```autohotkey
__New(T, ptr, callbackCreateFlags := "") {
    super.__New(ptr, callbackCreateFlags)

    ; Register generic parameter types
    this.T := T
}
```

...and pass it around blindly (here the `IIterable` is passing it's generic argument to `IIterator`):

```autohotkey
; The return value of IIterable.First
return IIterator(this.T, output_)
```

We return values of its type by simply calling this function with the pointer we wish to wrap:

```autohotkey
; The return statement in IIterator.get_Current
return this.T.Call(output_)
```

The crucial point is that a bound constructor ***must always take a single pointer*** and return some object - it has absolutely no other requirements. In this example, the object returned from `IIterator.get_Current` is an `IKeyValuePair` interface with an anonymous function and `IJsonValue.Call` as its bound marshallers, but it could easily be a runtime class, an `HSTRING`, or a primitive. In our case, the `IKeyValuePair` can now use the functions bound to it marshal its methods' return values back into AutoHotkey.

To callers, this is entirely transparent:

```autohotkey
for(pair in myJsonObject) {
    switch (pair.value.valueType) {
        case JsonValueType.Boolean:
            <...>
        case JsonValueType.Number:
            <...>
        <...>
    }
}
```

It's important to note that parameterized interfaces know absolutely nothing about their parameters. *Runtime classes* contain all of the concrete type information, in the metadata and in the projection. This is the primary reason why you can't just cast an iterable object to an `IIterable` - `IIterable` doesn't actually encode any information about the things it iterates. Only classes which require `IIterable` have any information about its type parameters.

</details>

Further reading: [MSDN](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#parameterized-types)

### Method Overloads

The Windows Runtime [supports method overloads](https://learn.microsoft.com/en-us/uwp/winrt-cref/winrt-type-system#method-overloading), however, AutoHotkey does not. Instead, the generator uses the unique name provided by the metadata to distinguish between overloaded methods. For example, `Uri` has both a `CreateUri` and `CreateWithRelativeUri` method.

Additionally, because `__New` is also used to marshal pointers, class activation via `Call` is only supported for classes with argumentless constructors. Classes whose constructors take arguments have their constructors projected as static methods.

### Events

Windows Runtime events are projected using the same semantics as native AutoHotkey events like those of `Gui.Control` objects or [`OnError`](https://www.autohotkey.com/docs/v2/lib/OnError.htm). If a class has events, you register handlers to them using `On*`:

```autohotkey
notification := ToastNotification.CreateToastNotification(toastXml)
notification.OnActivated((toast, obj) => MsgBox("User clicked " String(obj.As(ToastActivatedEventArgs).Arguments)))
```

Events are called synchronously in the order in which they are registered. Like with other AutoHotkey events, you can prepend an event to the list by passing `-1` to the handler's second argument, or remove an event by passing `0`. Like with native AutoHotkey events, a handler can prevent the execution of further handlers by returning a non-zero Integer value. Note that this must be a pure Integer, not a numeric string.

> [!WARNING]
> Events are specific to wrapper class instances, not logical class instances. 
> 
> If, on the `OnActivated` handler above, you registered an event on the `toast` parameter, the event is immediately unregistered when that wrapper class falls out of scope, even though it refers to the same logical class instance as `notification`.

The projection's event handler is registered lazily the first time you register an event with it. It never unsubscribes from the event until the wrapper class falls out of scope, even if you remove all of your handlers from it.

WinRT events are always called in a new [thread](https://www.autohotkey.com/docs/v2/misc/Threads.htm), but every handler registered to the event is called in the same thread.

#### Error handling (or the lack thereof)

Uncaught errors thrown in WinRT event handlers are caught by the projection's handler. The projection will then return `E_FAIL` to the runtime (or the error's `number` property if it is an `OSError`). Depending on the event, the runtime may or may not raise an error in response to this.

> [!CAUTION]
> You should avoid throwing errors in WinRT event handlers, as they cannot be propagated, cannot reliably be detected, and may be lost if you don't retrieve the information soon enough.

The projection handler calls [`RoOriginateError`](https://learn.microsoft.com/en-us/windows/win32/api/roerrorapi/nf-roerrorapi-rooriginateerror) for any thrown errors to record the error with the runtime. Because this method only allows error messages up to 512 characters, the error's callstack is not included in it. You can [retrieve](https://stackoverflow.com/a/40584940) this error information by:
1. Calling [`GetRestrictedErrorInformation`](https://learn.microsoft.com/en-us/windows/win32/api/roerrorapi/nf-roerrorapi-getrestrictederrorinfo?redirectedfrom=MSDN) to retrieve an [`IRestrictedErrorInfo`](https://learn.microsoft.com/en-us/windows/win32/api/restrictederrorinfo/nn-restrictederrorinfo-irestrictederrorinfo?redirectedfrom=MSDN) interface
2. Calling that interface's [`GetErrorDetails`](https://learn.microsoft.com/en-us/windows/win32/api/restrictederrorinfo/nf-restrictederrorinfo-irestrictederrorinfo-geterrordetails) method.

WinRT errors work similarly to Win32's LastError system - if another method calls `RoOriginateError`, the previous error information will be lost.

#### Manually subscribing to events

You can manually subscribe to a WinRT event by:
1. Creating an interface implementation object with an `Invoke` method that takes the appropriate number of arguments
    - Note that the runtime will pass its arguments as pointers which your handler will need to marshal manually if you intend to use them.
2. Implementing the appropriate event handler with your implementation object
3. Passing the interface implementation to the appropriate `add_*` method

The returned value is an [`EventRegistrationToken`](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.eventregistrationtoken?view=winrt-26100) which can be passed to `remove_*` to unsubscribe from the event.

### Enumeration and `__Item`

Classes which require `IIterable` can be enumerated natively. The projection generates an [`__Enum`](https://www.autohotkey.com/docs/v2/Objects.htm#__Enum) method which internally calls `IIterable.First` to obtain an iterator. `IIterator` objects have [enum-compatible call methods](https://www.autohotkey.com/docs/v2/lib/Enumerator.htm), and can be used in for-loops directly.

```autohotkey
; WwwFormUrlDecoders are used to parse Url query parameters
decoder := WwwFormUrlDecoder.CreateWwwFormUrlDecoder("?param1=value1&param2=value2&param3=value3")
for(item in decoder) {
    MsgBox(String(item.Name) ": " String(item.Value))
}
```

Classes which require `IVector` or `IVectorView` can be indexed with [`__Item`](https://www.autohotkey.com/docs/v2/Objects.htm#__Item) using an Integer. Note that unlike native AutoHotkey arrays, WinRT arrays are always zero-indexed:
``` autohotkey
jsonArr := JsonArray.Parse("[0, 1, 2, 3]")
jsonArr[0] := JsonValue.CreateNumberValue(4.0)

MsgBox(jsonArr[0].GetNumber()) ; 4
```

Classes which implement `IMap` or `IMapView` can be similarly indexed with an object of the type of the map's key.

### Asynchronous Methods

Any method in the Windows Runtime which will more often than not take longer than 50ms will be [asynchronous](https://learn.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/concurrency) and will be suffixed with `-Async`. There is not always a synchronous variant of these. These methods run on background threads, so we can't use async programming patterns to their full potential with AHK. 

> [!CAUTION]
> ***It is never safe to register an event handler with an async action or operation***. Doing so ***will*** crash your program, either when the callback is registered it or when it is invoked. AutoHotkey is fundamentally single-threaded, there is no safe way to do true asynchronous programming with it.

An async method will return one of the following interfaces:
- [IAsyncAction](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.iasyncaction)
- [IAsyncActionWithProgress](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.iasyncactionwithprogress-1)
- [IAsyncOperation](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.iasyncoperation-1)
- [IAsyncOperationWithProgress](https://learn.microsoft.com/en-us/uwp/api/windows.foundation.iasyncoperationwithprogress-2)

The projection provides the following helper methods on each of these interfaces:
- `Await`: synchronously waits until the action is finished, then returns the result of the operation (or throws if it failed).
- `AwaitWithCallback`: starts a timer (default: 250ms) which polls the event until it finishes, the invokes a callback with a reference to the operation, which you can use to retrieve its results or handle failure.

Both of these can be configured with an optional timeout and polling rate.

Further reading:
- [C++/WinRT: Understanding Async | Kenny Kerr](https://kennykerrca.wordpress.com/2018/03/01/cppwinrt-understanding-async/)
- [C++/WinRT: Handling Async Completion | Keny Kerr](https://kennykerrca.wordpress.com/2018/03/08/cppwinrt-handling-async-completion/)