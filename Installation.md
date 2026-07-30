# 💾 Installation

Rzeka targets `net8.0` and depends only on `System.Reactive`.

```python
dotnet add package EternalGarden.Rzeka
```

## Eris debugger (optional)

For the browser-based [Eris](Eris) debugger, also install the dev server package.

> ⚗️ Add it to dev builds only so the WebSocket server (Fleck) doesn't ship in release.

```python
dotnet add package EternalGarden.Rzeka.Dev
```

## Godot 4

Godot does not resolve transitive NuGet dependencies, so add `System.Reactive` explicitly. If you also installed `EternalGarden.Rzeka.Dev`, add `Fleck` too.

```python
dotnet add package System.Reactive
dotnet add package Fleck  # only if using EternalGarden.Rzeka.Dev
```
