---
name: dotnet-desktop
description: >-
  Best practices for .NET desktop applications (WPF, WinForms, WinUI, MAUI
  Windows). Use when editing, creating, debugging, or reviewing .NET desktop
  projects, XAML, code-behind, ViewModels, or when the user mentions WPF,
  WinForms, WinUI, MAUI, or desktop UI on Windows.
---

# .NET Desktop Development

## Before Making Changes

1. Locate the solution (`.sln`) and startup project (`.csproj` with `OutputType` WinExe/Exe).
2. Identify the UI framework: WPF, WinForms, WinUI 3, or .NET MAUI (Windows).
3. Read surrounding code and match existing patterns (MVVM, DI, naming, folder layout).
4. Check target framework (`net8.0-windows`, `net9.0-windows`, etc.) and platform-specific TFM suffixes.

## Mandatory Build After Every Change

**This section is non-negotiable. Do not skip it.**

After **any** code change — no matter how small — you **MUST** build the solution before considering the task complete.

### Build workflow

1. Find the `.sln` file (search the repo if not obvious).
2. Run a full solution build:

```bash
dotnet build path/to/Solution.sln
```

On Windows, `dotnet build` is preferred. Use MSBuild only when the project requires it (e.g., certain WinUI/MAUI workloads):

```bash
msbuild path/to/Solution.sln -restore
```

3. If the build **fails**:
   - Read every error and warning that blocks the build.
   - Fix the root cause (do not suppress or ignore).
   - Rebuild until the solution compiles with **zero errors**.
4. If the build **succeeds**, report the result briefly (e.g., "Build succeeded, 0 errors").
5. **Never** mark a task done, ask the user to test, or move on without a successful build.
6. **Never** assume a change compiles — always verify.

### When to build specific projects

- Changed a single project and the solution is large? Still prefer full solution build unless the user explicitly scoped to one project:

```bash
dotnet build path/to/Project.csproj
```

- Added NuGet packages, changed project references, or modified `.csproj` / `.sln`? Always build the full solution.

## Architecture and Patterns

### WPF / WinUI — prefer MVVM

- Keep logic out of code-behind. Use ViewModels with `INotifyPropertyChanged` or CommunityToolkit.Mvvm source generators (`ObservableProperty`, `RelayCommand`).
- Bind UI to ViewModel properties and commands; avoid event handlers that contain business logic.
- Use `DataContext` in XAML or set it once in the view constructor / DI container.
- Prefer `Binding` and `Command` over manual control manipulation in code-behind.

### WinForms

- Keep forms thin; extract logic into services or presenter classes.
- Designer-generated code (`*.Designer.cs`) is auto-maintained — do not hand-edit it.
- Dispose resources (`IDisposable`, `using`) especially for timers, sockets, and file handles.

### Dependency injection

- Register services in `App.xaml.cs`, `Program.cs`, or `Host.CreateDefaultBuilder`.
- Inject dependencies via constructor; avoid service locator and static singletons.
- Use appropriate lifetimes: `Singleton` for app-wide state, `Transient` for ViewModels/views.

## Threading and UI

- **All UI updates must run on the UI thread.**
- WPF: `Application.Current.Dispatcher.Invoke` / `InvokeAsync`
- WinForms: `Control.Invoke` / `BeginInvoke`
- WinUI / MAUI: `DispatcherQueue.TryEnqueue`
- Long-running work belongs on background threads (`Task.Run`, `BackgroundWorker`); marshal results back to UI.
- Never block the UI thread with `.Result`, `.Wait()`, or synchronous I/O.

## XAML Guidelines (WPF / WinUI)

- Set `x:Name` only when code-behind or tests need direct access; prefer bindings.
- Use `StaticResource` / `DynamicResource` for shared styles; define resources in `App.xaml` or merged dictionaries.
- Avoid hard-coded sizes and colors — use styles, themes, and `{x:Static}` where appropriate.
- Keep XAML readable: one primary element per line for complex trees, consistent attribute ordering.

## Code Quality

- Enable nullable reference types; annotate APIs with `?` and guard null inputs.
- Prefer `async`/`await` for I/O; use `ConfigureAwait(true)` on UI-bound continuations (or omit when on UI context).
- Implement `IDisposable`/`IAsyncDisposable` for views and services holding unmanaged or scoped resources.
- Use `CancellationToken` for cancellable background operations tied to view lifecycle.
- Follow existing naming: PascalCase for public members, `_camelCase` for private fields if that is the project convention.

## Project and Package Conventions

- Match the existing TFM (e.g., `net8.0-windows10.0.19041.0` for WinUI).
- Add packages via `dotnet add package`; do not hand-edit versions unless the project already does.
- Keep platform-specific code in platform folders or use `#if WINDOWS` / partial classes for MAUI.
- Do not commit `bin/`, `obj/`, or user-specific `.csproj.user` files.

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Updating UI from background thread | Marshal via dispatcher |
| Memory leaks from event subscriptions | Unsubscribe in `Unloaded` / `Dispose` |
| Broken bindings (silent) | Check Output window; enable binding errors |
| Hard-coded paths | Use `AppContext.BaseDirectory`, settings, or DI config |
| Bloated code-behind | Move logic to ViewModel or service |
| Stale build after rename/refactor | Rebuild full solution (see mandatory build rule) |

## Task Completion Checklist

Before finishing any .NET desktop task:

- [ ] Changes follow existing project patterns and framework conventions
- [ ] UI thread rules respected for any UI updates
- [ ] No new warnings introduced without justification
- [ ] **Solution builds successfully with zero errors** (mandatory)
- [ ] User informed of build result
