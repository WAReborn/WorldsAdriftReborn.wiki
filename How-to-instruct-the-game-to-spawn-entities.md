# Spawn entities in Worlds Adrift

Once the player wants to enter the game world and after skipping the intro video the game will start to establish a connection to the game server(s). This is done by speaking to the `CoreSdkDll.dll` which was provided by Spatial OS. As we can not use that we need to replace it with our own, so first lets see how the game did this.

## Communication between Worlds Adrift and Spatial OS

When we look into `game_root\UnityClient@Windows_Data\Plugins\` we can find the Spatial OS dll called `CoreSdkDll.dll`. It is compiled C++ code so not very fun to work through its disassembly. But we can look at how the game talked to it by looking at the games code using tools like dnspy.

With a bit of search we can find the `WorkerProtocol` class in `Improbable.WorkerSdkCsharp.dll` (`.dll` files with the games code can be found in `game_root\UnityClient@Windows_Data\Managed\`).
This class has a lot of methods that seem to call methods out of the `CoreSdkDll.dll`, and some look very interesting:
```cs
[DllImport("CoreSdkDll", CallingConvention = CallingConvention.Cdecl, EntryPoint = "WorkerProtocol_Dispatcher_RegisterAddEntityCallback")]
public unsafe static extern void Dispatcher_RegisterAddEntityCallback(DispatcherHandle dispatcher, void* data, WorkerProtocol.AddEntityCallback callback);
```
The game seems to register callbacks which can be invoked at a later point to do *something* and it also passes a `DispatcherHandle` and some data, cool.
Now how can we make use of this? Exactly, we need to replace the `CoreSdkDll.dll` with our own one and provide the same methods as those the game wants to call. This is what [WorldsAdriftRebornCoreSdk](https://github.com/sp00ktober/WorldsAdriftReborn/tree/main/WorldsAdriftRebornCoreSdk) is intended to be.

We still dont know what these methods are intended to do, so lets look at the arguments passed.

### Arguments for the callback register methods

The first one is a `DispatcherHandle` which inherits from `CptrHandle` which inherits from `SafeHandle` which all basically comes down to an `IntPtr`. So its just a pointer to *something*.
The second argument is always a `void*` pointer, so also some data we do not know yet.
The last one is interesting, it is a unmanaged function pointer as you can see here:
```cs
[UnmanagedFunctionPointer(CallingConvention.Cdecl)]
public unsafe delegate void AddEntityCallback(void* user_data, WorkerProtocol.AddEntityOp* op);
```
This means the game passes a pointer to a method to the SDK and expects it to call it at some point! And we can also see the arguments that method expects to receive.

## Building the skeleton (of the SDK)

So now that we have an idea of what the game expects we can start to feed it. Lets start with the first argument for the above methods. It seems we can pass a pointer to some structure to each of those register calls, that means the game does not really care about what it truly is. So we can just define our own one in the SDK. But how does the game optain a pointer to that object? Luckily there is also a `Dispatcher_Create()` which expects such pointer as return value and the game is calling it when bootstrapping its connection to the game server.

So we define our [Dispatcher](https://github.com/sp00ktober/WorldsAdriftReborn/blob/main/WorldsAdriftRebornCoreSdk/Dispatcher.h) as we like and [create and return](https://github.com/sp00ktober/WorldsAdriftReborn/blob/b329c771236e452251a9516902242eefa39ee02c/WorldsAdriftRebornCoreSdk/Exports.cpp#L20) it once the game requests it.

As the game will store the pointer to it for us we dont need to do it in the SDK, the game will hand it over to us on each register call. Also there is a seperate call to destroy it once its not needed anymore.
We also know how the callback methods should look like from the previous section, so we can [define them in the SDK](https://github.com/sp00ktober/WorldsAdriftReborn/blob/main/WorldsAdriftRebornCoreSdk/Callbacks.h) already and make use of them in the Dispatcher (that means store them there).

Thats it for the first and last argument, but what does the second one do? Looking at where the register methods are called in the game we can find out that the game creates a `GCHandle` and passes that to the methods. We don't know yet where its used again but we can store it in the Dispatcher for now.

## When does the game expect us to call the callbacks?

Now that we have our baisc SDK layout we can start the game and let it run until it hits our SDK replacement. Then we can observe how and when it calls the methods that we provide. Doing that we can see that it starts to fall into a loop pattern once the initial setup is done, which you can see in our SDK code (we hide some invocations because its a repeated pattern)

```c++
void hook(const std::string& method) {
    if (
        method != "WorkerProtocol_Connection_IsConnected" && // The game checks periodically the connection
        method != "WorkerProtocol_Connection_GetOpList" && // The game gets periodically an op list
        method != "WorkerProtocol_Dispatcher_Process" && // The game process events periodically
        method != "WorkerProtocol_OpList_Destroy" // The game disposes of the op list after processing events
    ) {
        Logger::Debug("Invoked " + method);
    }
}
```
Looking at `public static extern OpListHandle WorkerProtocol_Connection_GetOpList(ConnectionHandle connection, uint timeout_millis)` and `WorkerProtocol_Dispatcher_Process(DispatcherHandle dispatcher, OpListHandle op_list)` we can see that the game requests a list of instructions and then sends it back to the Dispatcher to process it. As `OpListHandle` is again just a pointer to some structure we can define it our self in the SDK which we did [here](https://github.com/sp00ktober/WorldsAdriftReborn/blob/main/WorldsAdriftRebornCoreSdk/OpList.h).

That means we can decide when we want to do stuff because we (perspective of the SDK) are in charge of giving the game a list of instructions. The `OpList` basically contains the arguments that the game expects in the callbacks that it did register earlier. So we can now fill the `OpList`, pass it to the game and process it once the game asks us to do so. But what to we put into the structs that we have in our `OpList`?

## Loading Assets

To spawn an entity it must first be loaded, for this there is the `AssetLoadRequestOp` structure which defines an `AssetType`, `Name`, `Context` and a `Url`. We only need the `Name` and `Context` tho. But how does this work? To find out we need to follow the calls through the game that happen when we invoke the callback that the game registered, and this can be a bit tricky.

In the constructor of the Dispatcher the game does the following.
```cs
this.assetLoadRequestThunk = new WorkerProtocol.AssetLoadRequestCallback(Dispatcher.AssetLoadRequestThunk);
WorkerProtocol.Dispatcher_RegisterAssetLoadRequestCallback(this.dispatcher, data, this.assetLoadRequestThunk);
```
So we are infact calling `Dispatcher.AssetLoadRequestThunk(void* dispatcherHandlePtr, WorkerProtocol.AssetLoadRequestOp* op)` when we invoke the callback through the SDK. This method has the following lines in it:
```cs
Dispatcher dispatcher = Dispatcher.DispatcherFromHandlePtr(dispatcherHandlePtr);
AssetLoadRequestOp op2;
op2.AssetType = ApiInterop.FromUtf8Cstr(op->AssetType);
op2.Context = ApiInterop.FromUtf8Cstr(op->Context);
op2.Name = ApiInterop.FromUtf8Cstr(op->Name);
op2.Url = ApiInterop.FromUtf8Cstr(op->Url);
dispatcher.assetLoadRequestCallbacks.InvokeAll(op2);
```
Looking at the dispatcher we see this is the `GCHandle` from earlier which got passed when registering the callbacks, so as we stored it in our Dispatcher we can just pass it back here.
Then we can see that at the end a list of internal callbacks is invoked and the `AssetLoadRequestOp` just gets handed on to those.

Searching for places where `assetLoadRequestCallbacks` gets used leads us back to `Improbable.Worker.Dispatcher.OnAssetLoad(Action<AssetLoadRequestOp> callback)` where the passed callback gets added: `this.assetLoadRequestCallbacks.Add(this.currentCallbackKey, callback);`
So we need to look where `OnAssetLoad()` gets called, which is in `Improbable.Unity.Core.DispatchEventHandler.ConnectionReady()`:
```cs
SpatialOS.Dispatcher.OnAssetLoad(new Action<AssetLoadRequestOp>(this.OnAssetLoad));
```
Looking at the last `OnAssetLoad` method we can see that it infact is responsible for loading assets based on what we entered in the `AssetLoadRequestOp`:
```cs
private void OnAssetLoad(AssetLoadRequestOp assetLoad)
{
	this.templateProvider.PrepareTemplate(DispatchEventHandler.GetPrefabNameWithContext(assetLoad.Name, assetLoad.Context), delegate(string prefabName)
	{
		this.OnAssetTemplatePrepared(assetLoad);
	}, delegate(Exception err)
	{
		this.OnAssetTemplateError(err, assetLoad);
	});
}
```

## Spawning Entities

This is very similar to the above section, except that the last method that gets invoked is `Improbable.Unity.Core.EntityEventHandler.AddEntity()` which itself is an action mapped to `Improbable.Unity.Core.DispatchEventHandler.AddEntity()`. In there you will find the entry point of the game instantiating and building the requested entity, going through that is something for another wiki entry.