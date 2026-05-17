# 🖇️ Async Operations

Rzeka is single-threaded, but your game will have async operations - resource loading, network calls, save/load, etc. The pattern for handling these is:

1. Wrap the async API in `Observable.Create` to bring it into Rx
2. Inside that wrapper, **manually attach circumstances** with `.WithCircumstances()` while you still have the triggering matter in scope
3. **Return to the main thread** with `.ObserveOn(mainThreadScheduler)` before the result re-enters the rzeka chain

Rzeka's automatic circumstance tracking cannot follow across an async boundary. Inside `Observable.Create`, the async callback fires later - potentially after other emissions have passed through the chain. By attaching circumstances manually at the point where you still hold the original trigger, you preserve the causal link.

The same boundary also breaks rzeka's single-thread requirement. The async callback fires on a background thread, so emitting from inside it sends downstream spells off-thread and trips Eris's off-thread guard. `.ObserveOn(scheduler)` shifts emissions back to the main thread before they re-enter the river - see [Hosting rzeka in Godot](Getting-Started#hosting-rzeka-in-godot) for where the scheduler comes from.

```csharp
// Wrap an async engine operation as an Observable
internal static class ResourceLoaderObservable
{
    public static IObservable<LoadSceneResponse> ObservableAsyncSceneLoad(
        this IObservable<LoadSceneRequest> source,
        SceneArchive sceneArchive,
        IScheduler mainThread)
    {
        return Observable.Create<LoadSceneResponse>(observer =>
        {
            return source.Subscribe(request =>
            {
                SceneDescriptor descriptor = sceneArchive
                    .GetSceneDescriptor(request.SceneType, request.SceneVersion);

                // Async boundary - this callback fires later, on whatever
                // thread the engine's loader returns on
                BeginAsyncSceneLoad(descriptor, handle =>
                {
                    LoadSceneResponse response = handle.Succeeded
                        ? new LoadSceneResponse(request, handle.Result)
                        : new LoadSceneResponse(request);

                    // Manually attach circumstances - we still have `request` in scope
                    response = response.WithCircumstances<LoadSceneResponse>(request);

                    observer.OnNext(response);
                });
            });
        })
        // Shift emissions back to the main thread before re-entering the river
        .ObserveOn(mainThread);
    }
}
```

Then use it inside a Loom normally, passing in the main-thread scheduler your hosting layer provides:

```csharp
Q += rzeka.Loom<LoadSceneRequest, LoadSceneResponse>(
    this,
    requests => requests.ObservableAsyncSceneLoad(sceneArchive, River.MainThread)
);
```

Because the output matter already has circumstances attached, Loom's automatic tracking steps aside and preserves them.

> 📜🧨 **Important:** Only use this pattern when crossing a genuine async boundary. For synchronous Loom chains, let Rzeka handle circumstances automatically - don't attach them manually "just in case", as that silently disables the automatic tracking for that emission.
