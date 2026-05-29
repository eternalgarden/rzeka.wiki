# 🪃 Async Operations

Rzeka is single-threaded, but your crafted dimension will have async operations - resource loading, network calls, save/load, etc. The pattern for handling these is:

1. Wrap the async API in `Observable.Create` to bring it into Rx
2. Inside that wrapper, **manually attach circumstances** with `.WithCircumstances()` while you still have the triggering matter in scope
    - Rzeka's automatic circumstance attachment does **not** follow across an async magic boundary.
    - Because by the time you generate a response another request might have already arrived.
    - Nothing breaks if you don't attach the circumstances, simply Eris won't be able to track and show you the casual chain in those cases.
3. **Return to the main thread** with `.ObserveOn(rzeka.MainThread)` after the async callback, which fires on a background thread, before the result re-enters the user portion of the chain
    - This is actually very important and forgetting this wil mean breaking rzeka's single-threaded contract.
    - Eris will loudly scream when that happens so make sure you are visiting her debugger realm often.

> 📜🌟 Reminder! Check out `SceneLoader.cs` [in the example rzeka game made in godot "little-river"](https://github.com/eternalgarden/little-river).

> 📜 **What rzeka does for you, and where the user is responsible.** Conjuring spell outputs (Strand, Loom, Shuttle) are now structurally guaranteed on the main thread - rzeka auto-injects `.ObserveOn(mainThread)` at the end of every conjuring chain, so the next spell's input always arrives on the main thread. What rzeka *cannot* do is marshal the work happening inside your async lambda. Anything between an `await` (or async callback) and the spell output runs on whatever thread the async API returned on - that's where the user-side `.ObserveOn(rzeka.MainThread)` is load-bearing. See [Threading](Getting-Started#threading) for the full responsibility split.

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

Then use it inside a Loom normally, passing the river's `rzeka.MainThread` scheduler (or your hosting layer's equivalent):

```csharp
Q += rzeka.Loom<LoadSceneRequest, LoadSceneResponse>(
    this,
    requests => requests.ObservableAsyncSceneLoad(sceneArchive, rzeka.MainThread)
);
```

Because the output matter already has circumstances attached, Loom's automatic tracking steps aside and preserves them.

## What goes wrong without this pattern

If you skip step 2 (manual stamping):
- **Your game runs fine.** Nothing crashes, no errors.
- **Eris's matter graph shows the response with `Missing` circumstances** - the causal link between request and response is broken in the debugger. You lose the ability to trace "what caused this response?" because the request never got recorded as a parent.
- The damage is invisible at runtime; you only notice when you open Eris and the chain is fragmented.

If you skip step 3 (`.ObserveOn(rzeka.MainThread)`):
- **Eris whispers a Horror**: `Off-thread matter: LoadSceneResponse (Shaped) via Looming spell by ...`. Look for these in the dev debugger or your log output - they're rzeka's signal that the structural invariant has been violated.
- **Downstream consumers run on a worker thread.** Any Godot Node access (`AddChild`, property reads, scene-tree traversal) from inside the consumer's subscription is undefined behavior - sometimes it works, sometimes it crashes with cryptic engine errors, sometimes it silently corrupts internal state.
- **`CallDeferred` will paper over some cases** (it's safe to call from any thread), but property reads and inline mutations won't.

A typical "I forgot the ObserveOn" symptom in Godot: random crashes deep inside `Node.GetChild` or `Node.AddChild` calls that have nothing visibly wrong with them, recurring near the same async operation. If you see that pattern, check whether the spell that fed those calls came through an async boundary without an `ObserveOn`.

> 📜🧨 **Important:** Only use this pattern when crossing a genuine async boundary. For synchronous Loom chains, let Rzeka handle circumstances automatically - don't attach them manually "just in case", as that silently disables the automatic tracking for that emission.
