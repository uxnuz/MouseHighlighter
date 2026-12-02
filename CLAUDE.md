# MouseHighlighter

Windows tray app (C# / WPF, .NET Framework 4.8, built with the .NET SDK) that highlights the mouse cursor and shows click ripples. UI text, comments and docs are in Korean — keep them Korean.

## Read first
- `README.md` — what the app does, folder layout
- `docs/구조.md` — architecture, data flow, design decisions, full settings table
- `docs/수정-가이드.md` — step-by-step recipes (e.g. adding a slider setting), rules, troubleshooting

## Commands
- Run for development: `dotnet run --project MouseHighlighter.csproj -- --settings` (opens the settings window on start; only one instance can run — a named mutex blocks a second one)
- Build the shareable exe: `dotnet publish MouseHighlighter.csproj -p:PublishProfile=Share`, or run `exe 다시 만들기.bat`. This produces a ~150KB `MouseHighlighter.exe` at the project root (built in `bin\share\`, then copied by the `CopyExeToRoot` target). It runs on the .NET Framework 4.8 that ships with Windows 10 (1903+) and 11, so nothing else needs installing.
- Kill a running instance before publishing (the exe is locked otherwise): `taskkill /im MouseHighlighter.exe /f`

## Rules that are easy to break
- Never read files next to the exe. People share only the exe. Embed resources instead; persist only to `%AppData%\MouseHighlighter\settings.json`.
- Target is `net48`: no NuGet packages (they would add DLLs next to the exe), and no APIs that only exist in modern .NET (e.g. `Math.Clamp`, `System.Text.Json`). Settings JSON uses the built-in `JavaScriptSerializer`.
- Going back to modern .NET makes the exe ~72MB (self-contained), which is why it was switched to 4.8. Don't switch back.
- Don't set `PublishDir` to the project folder itself. The SDK then excludes all sources (error CS5001).
- Overlay windows must derive from `OverlayWindow` and be positioned with `NativeMethods.CenterWindowAt` (physical pixels, PerMonitorV2). Don't use `Left`/`Top`.
- `CenterWindowAt` compares against the window's real rect (`GetWindowRect`), not a cached cursor position or a computed size. Don't add an "only when the cursor moved" shortcut: Windows can move the window on its own (sleep resume, monitor reconnect), and the circle then stayed misaligned.
- Any `CompositionTarget.Rendering` subscription must be removed when its effect is off, or idle CPU stays at ~3%.
- On/off decisions live only in `App.UpdateActiveState()`. After changing `Settings.Current`, call `Settings.NotifyChanged()`.
- Keep the low-level mouse hook callback fast. A slow callback lags the mouse system-wide.
