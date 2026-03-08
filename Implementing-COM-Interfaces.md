The projection provides a relatively simple way to _implement_ COM interfaces as well as use them. Interfaces are implemented via "implementation objects" which define the methods to call; `Win32ComInterface` will create [callback addresses](https://www.autohotkey.com/docs/v2/lib/CallbackCreate.htm) and populate the virtual function table appropriately automatically.

To implement an interface instead of initialize one with a pointer, simply pass an implementation object to its constructor.

> [!IMPORTANT]
> When you're done using your implemented interface, you must call `Dispose()` on it, or your script will leak callback pointers and the objects which contain their functions.

#### Reference Counting
COM interface implementation proxies store their reference count in the `refCount` property. You should never modify this value directly. If the AutoHotkey object falls out of scope with a reference count greater than zero, a MemoryError is thrown.

`refCount` is always -1 for interfaces created at pointers.

### Implementing [`IWinHttpRequestEvents`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-interface)
As an example, let's implement the [`IWinHttpRequestEvents`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-interface), which allows us to make asynchronous HTTP requests with [`WinHttpRequest`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequest-interface) objects. To start, we'll need an implementation object. For this example, we'll define it in a class. `IWinHttpRequestEvents` defines four methods:
Method | Description
--- | ---
[`OnError`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-onerror) | Occurs when there is a run-time error in the application.
[`OnResponseDataAvailable`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-onresponsedataavailable) | Occurs when data is available from the response.
[`OnResponseFinished`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-onresponsefinished) | Occurs when the response data is complete.
[`OnResponseStart`](https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-onresponsestart) | Occurs when the response data starts to be received.

Let's take a look at the signature for `OnResponseStart`:
```c++
void OnResponseStart(
  [in] long Status,
  [in] BSTR ContentType
);
```

In C++, the method takes two parameters. However, in actual practice the first parameter of the function is the object pointer (see also [Implementing IUnknown in C](https://learn.microsoft.com/en-us/office/client-developer/outlook/mapi/implementing-iunknown-in-c)). For our purposes, this is a pointer to the virtual function table of the interface, which can potentially be used to call other interface functions should we need to. This means that in AutoHotkey, we need prepend an extra parameter to our methods. Note the additional vTbl parameter below.

For our implementation of `IWinHttpRequestEvents`, we'll only worry about errors and when the event is finished:

```autohotkey
class WinHttpRequestEventSink{
    doneCallback := (*) => MsgBox("done!")

    ;https://learn.microsoft.com/en-us/windows/win32/winhttp/iwinhttprequestevents-onerror
    OnError(vTbl, errorNumber, errorDescription){
        desc := BSTR({Value: errorDescription})
        throw Error(Format("(0x{1:0X}) {2}", errorNumber, String(desc)))
    }

    OnResponseDataAvailable(vTbl, data){
        ; do stuff
    }

    OnResponseStart(vTbl, status, contentType){
        ; do stuff
    }

    OnResponseFinished(vTbl){
        this.doneCallback.Call()
    }
}
```

If implementing an interface with an anonymous object, remember that [fat arrow functions](https://www.autohotkey.com/docs/v2/Variables.htm#fat-arrow) _also_ need to account for the implicit `this` which is passed to all functions:

```autohotkey
eventSink := IWinHttpRequestEvents({
    OnError(_this, vTbl, errorNumber, errorDesc) => MyFunc()
    <...>
})
```

Note also that the names of our methods must exactly match the names of the functions in the metadata, and we must implement all interface methods. However, we do _not_ need to implement `IUnknown` methods; default implementations have been provided. Failing to implement a method will cause an error. Now we can simply create an instance of this object and pass it to an interface constructor:

```autohotkey
eventSink := WinHttpRequestEventSink()
eventSinkInterface := IWinHttpRequestEvents(eventSink)
```

`Win32Interface.Implement` will handle creating the virtual function table, and `__Delete` will clean up the callback pointers for automatically. Note that you now need to manage the lifetimes of _both_ the implementation object and the interface. To functions that deal with Com interfaces, tn interface proxy created this way is indistinguishable from an interface implemented by e.g. a dll (without poking around its "private" backing fields).

#### Other Callback Options
By default, when creating callback addresses, `Win32ComInterface` will use the default [`CallbackCreate`](https://www.autohotkey.com/docs/v2/lib/CallbackCreate.htm) options:

> If blank or omitted, a new [thread](https://www.autohotkey.com/docs/v2/misc/Threads.htm) will be started each time _Function_ is called, the standard calling convention will be used, and the parameters will be passed individually to _Function_.

This is the appropriate for our event handler, but that may not be the case in all scenarios. You can include any of the `CallbackCreate` options as the second argument to `Win32ComInterface`'s constructor, and it will use them when creating the callbacks:

```autohotkey
eventSink := WinHttpRequestEventSink()
eventSinkInterface := IWinHttpRequestEvents(eventSink, "Fast")
```