# 🏹 Eris

Eris is rzeka's internal debugger princess. She records all spell lifecycle events (created, has mana, no mana, forgotten), every matter emission/receival occurence (along with their Circumstances) & every message/exception you send to rzeka. 

> 📜🧚🏻‍♀️ She watches with curiosity how your project turns into chaos, but since she is its rather kind goddess, she can and will show you the way out. Only to wait for you to fall into it again in a new fashion - and so the [lorentian butterfly](https://en.wikipedia.org/wiki/Lorenz_system) cycle continues.

<!-- TODO: re-enable once WHDIG crash-dump format is properly implemented.
"...so that diagnostic data is available for crash dumps ([WHDIG files](url))." -->

## Live Debugger

Debugger is browser-based, it requires a separate `Rzeka.Dev` dependency (that you strip from production builds) and it connects to your game over WebSocket.

Current features:
- matter flow
- matter casuality tree
- logging

It all works in real time and requires none in-game UI from you.

> 📜🌱 **Godot sidenote**: It works both when you run the game in editor and just as well in your built game as long as you don't strop the `Rzeka.Dev` package from it (which you probably should do for your final production builds).

> 📜🚧 Live spell status visualisation - including mana state and lifecycle transitions - is planned but not yet implemented in the UI.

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

IRzeka rzeka = spring.Create("Styx", mainThread: ...);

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