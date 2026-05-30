# 🪃 Async Operations

Rzeka is single-threaded, but your crafted dimension will have async operations - resource loading, network calls, save/load, etc. The pattern for handling these is:

> 📜🌟 Reminder! Check out `SceneLoader.cs` [in the example rzeka game made in godot "little-river"](https://github.com/eternalgarden/little-river).

1. Wrap the async API in `Observable.Create` to bring it into Rx.
2. Inside that wrapper, **manually attach circumstances** with `.WithCircumstances()` while you still have the triggering matter in scope.
    - Rzeka's automatic circumstance attachment does **not** follow across an async magic boundary.
    - ^ Because by the time you generate a response another request might have already arrived.
    - Nothing breaks if you don't attach the circumstances, simply Eris won't be able to track and show you the casual chain in those cases.
3. **If you do engine work after the async boundary, return to the main thread** with `.ObserveOn(rzeka.MainThread)` *in front of that work*.
    - The async callback fires on a background thread.
    - Rzeka already moves the *emission* back to the main thread for you at the tail of every conjuring chain (Strand, Loom, Shuttle), so the matter is always published, the recorded occurrence is on the main thread, and the next spell's input always arrives on the main thread. You do **not** need `ObserveOn` just to emit safely.
    - What rzeka *cannot* do is move the work happening **inside** your lambda after the `await` / callback - any Node access, property read, or scene-tree mutation there runs off-thread. That is where the user-side `.ObserveOn(rzeka.MainThread)` is load-bearing, and it must sit *before* that work.

> 📜 **What rzeka does for you, and where the user is responsible.** Conjuring spell outputs (Strand, Loom, Shuttle) are structurally guaranteed on the main thread - rzeka auto-injects `.ObserveOn(mainThread)` at the end of every conjuring chain, *before* it records the `MatterOccurence` and publishes into the river. So the emission, the occurrence, and the next spell's input all land on the main thread no matter what thread your async callback fired on. What rzeka *cannot* do is move the work happening **inside** your async lambda back onto the main thread. Anything you do after an `await` (or inside an async callback) - especially engine calls - runs on whatever thread the async API returned on, and rzeka's tail hop is downstream of it, so it can't save you. That's where a user-side `.ObserveOn(rzeka.MainThread)`, placed *before* the engine work, is load-bearing. See [Threading](Getting-Started#threading) for the full responsibility split.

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

                    // This callback only builds a matter and emits it - no engine
                    // calls here, so no ObserveOn is needed. Rzeka shifts this
                    // OnNext back onto the main thread at the tail of the spell chain.
                    observer.OnNext(response);
                });
            });
        });
    }
}
```

Then use it inside a Loom normally:

```csharp
Q += rzeka.Loom<LoadSceneRequest, LoadSceneResponse>(
    this,
    requests => requests.ObservableAsyncSceneLoad(sceneArchive, rzeka.MainThread)
);
```

Because the output matter already has circumstances attached, Loom's automatic tracking steps aside and preserves them.

> 📜⚙️ Note that `mainThread` is still passed in above even though the helper no longer calls `ObserveOn` itself - it's there for the moment you *do* add post-async engine work (see the next section). If your helper never touches the engine after the async boundary, you can drop the parameter entirely.

## When the user-side `ObserveOn` is actually load-bearing

The return to the main thread matters the moment you do **engine work between the async boundary and the spell output**. The canonical "build a matter and emit it" callback above does no engine work, so its emission is safe on its own. But if you need to touch the scene tree with the result, the work has to run on the main thread, and rzeka's tail hop is too late to help it:

```csharp
return Observable.Create<LoadSceneResponse>(observer =>
{
    return source.Subscribe(request =>
    {
        BeginAsyncSceneLoad(descriptor, handle =>
        {
            // Still on the loader's background thread here.
            LoadSceneResponse response = handle.Succeeded
                ? new LoadSceneResponse(request, handle.Result)
                : new LoadSceneResponse(request);

            response = response.WithCircumstances<LoadSceneResponse>(request);
            observer.OnNext(response);
        });
    });
})
.ObserveOn(mainThread)                          // ...return to the main thread first...
.Do(r =>
{
    if (r.WasSuccessful)
        someParentNode.AddChild(r.SceneInstance); // ...THEN touch the engine, safely.
});
```

Here the `.ObserveOn(mainThread)` is genuinely load-bearing: without it, `AddChild` runs on the loader's worker thread. The rule of thumb is - **return to the main thread in front of engine work, not in front of the river.** The river moves itself back on its own.

## What goes wrong without each step

If you skip step 2 (manual stamping):
- **Your game runs fine.** Nothing crashes, no errors.
- **Eris's matter graph shows the response with `Missing` circumstances** - the causal link between request and response is broken in the debugger. You lose the ability to trace "what caused this response?" because the request never got recorded as a parent.
- The damage is invisible at runtime; you only notice when you open Eris and the chain is fragmented.

If you skip step 3 (`.ObserveOn(rzeka.MainThread)`) **but only do engine work after the async boundary without it**:
- **That work runs on a worker thread.** Any Godot Node access (`AddChild`, property reads, scene-tree traversal) from inside your async callback or post-`await` code is undefined behavior - sometimes it works, sometimes it crashes with cryptic engine errors, sometimes it silently corrupts internal state.
- **`CallDeferred` will paper over some cases** (it's safe to call from any thread), but property reads and inline mutations won't.

A typical symptom in Godot: random crashes deep inside `Node.GetChild` or `Node.AddChild` calls that have nothing visibly wrong with them, recurring near the same async operation. If you see that pattern, check whether you're touching the engine inside an async callback without an `ObserveOn` in front of it.

> 📜🧵 **What you do *not* need to worry about.** Skipping `ObserveOn` on a callback that only builds a matter and emits it (like the first example) is harmless - the emission, the recorded `MatterOccurence`, and the next spell's input are all returned to the main thread for you by the tail hop. Eris will **not** raise an off-thread Horror in that case, because the occurrence is recorded after rzeka's internal `ObserveOn`. The off-thread warning is reserved for things rzeka genuinely can't shift back - notably off-thread `Pluck`.

> 📜🧨 **Important:** Only use the manual-circumstance pattern (step 2) when crossing a genuine async boundary. For synchronous Loom chains, let Rzeka handle circumstances automatically - don't attach them manually "just in case", as that silently disables the automatic tracking for that emission.
