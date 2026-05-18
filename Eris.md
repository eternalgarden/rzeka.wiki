# 🏹 Eris

> 📜 Eris is rzeka's internal debugger princess. She records all spell lifecycle events (created, has mana, no mana, forgotten), every matter emission/receival occurence (along with their Circumstances) & every message/exception you send to rzeka. 
> 
> She watches with curiosity how your project turns into chaos, but since she is a kind goddess of it, she can and will show you the way out (only to wait for you to fall in again in a new fashion which brings her lighthearted joy).

Eris runs in core and is always active, even in release builds.

<!-- TODO: re-enable once WHDIG crash-dump format is properly implemented.
"...so that diagnostic data is available for crash dumps ([WHDIG files](url))." -->

## Live Debugger

Rzeka ships with a browser-based debugger that connects to your game over WebSocket. It shows matter flow and messages in real time - no in-game UI needed.

> 📜🚧 Live spell status visualisation - including mana state and lifecycle transitions - is planned but not yet implemented in the UI. The occurrences are still recorded internally, only the in-browser visualisation is pending.

### Setup

1. Install the `EternalGarden.Rzeka.Dev` package in your game project (dev builds only - see [Installation](Installation)).

> 📜 Remove the `EternalGarden.Rzeka.Dev` reference for release builds - Eris continues recording internally, the WebSocket server simply isn't started. But for your development builds you might want to keep it since the browser debugger will work for you then aswell, might be handy.

2. In your game initialization, call `EnableDevServer` on the `Spring` before creating the river:

```csharp
// On startup:
var spring = new Spring();

#if DEBUG
IDisposable devServer = spring.EnableDevServer(); // starts WebSocket on ws://127.0.0.1:10470

// You can override the default 10470 port with:
[...] = spring.EnableDevServer(port: 9222)
// But then after opening browser debugger you must suffix its localhost url with: #port9222
#endif

IRzeka rzeka = spring.Create("MyGame");

// On quit:
rzeka.Dispose();

#if DEBUG
devServer.Dispose();
#endif
```

3. Clone this repository and `cd` into `rzeka/ui`
3. Start the Eris UI:

```bash
cd rzeka/ui
npm install   # first time only
npm run dev
# then 
```

4. Go in your browser to the localhost url that got printed in your terminal after `npm run dev`, by default `http://localhost:5173`.

The debugger auto-connects to the game's WebSocket server. If the game isn't running, it attempts reconnection automatically every 3 seconds.

> 📜 On Firefox you might want to go to `about:config` and set the setting `network.websocket.delay-failed-reconnects` to `false`. Otherwise there will be a big delay between reconnection attempts. Dunno if same thing happens on Chrome.

### describeOwner

By default Eris groups `who`s (_who emitted/received certain matter_) by type only - so 50 instances of the same class look identical in the debugger. You can pass a `describeOwner` lambda to `Spring.Create` to give each instance a label:

 ```csharp
 IRzeka rzeka = spring.Create(
     name: "MyGame",
     describeOwner: who => (who as Node)?.Name   // Godot
 );
 ```

> 📜 The hook is engine-specific - Unity callers can instead use `MonoBehaviour.gameObject.name`, plain C# callers can leave the hook off or implement something like a custom INamedOwner interface with a name getter.

## Running the Demo

A demo test is included that spins up Rzeka with sample spells and emits matter on timers, useful for developing the UI or verifying the debug pipeline:

Terminal 1 - start the UI
- `cd rzeka/ui`
- `npm run dev`

Terminal 2 - run the demo (30 seconds)
- `cd rzeka/tests`
- `dotnet test --filter "FullyQualifiedName~DebugServerDemo" -- xUnit.MaxParallelThreads=1`

## Whisper

`IRzeka` exposes a `Whisper` method for emitting structured log messages into Eris from your game code. All whispers appear in the Eris UI alongside matter flow and spell lifecycle events.

Three severity levels are available via `RzekaMessageType`:
- `Hint` - informational
- `Hunch` - warning
- `Horror` - error

```csharp
// Simple info log (defaults to Hint)
rzeka.Whisper("Player respawned");

// With explicit severity
rzeka.Whisper("Save slot full", RzekaMessageType.Hunch);

// Exception - automatically Horror severity
rzeka.Whisper(exception);

// Exception with a message
rzeka.Whisper("Failed to load scene", exception);
```

You can optionally attach `IMatter` instances as circumstances, linking the message to the causal graph:

```csharp
rzeka.Whisper("Invalid state reached", RzekaMessageType.Horror, triggeringMatter);
```

Rzeka itself uses `Whisper` internally for thread violations and stream errors, so they appear in Eris alongside your own messages.
