# MC1271 Language 0.2.0

English-syntax scripting language, C# embedding SDK, Studio editor, CLI tester, 3D mesh preview, and Windows EXE builder.

## Install and run / 安装与运行

Windows x64 needs the **.NET 10 Desktop Runtime** for Studio and Setup. Run the signed `MC1271.Language.Setup.exe` to install per user, or extract the portable ZIP and open `MC1271.Studio.exe`. Setup installs into the current user's Local AppData and never imports a certificate or overwrites an existing version. On machines that don't trust the owner's certificate chain, Windows may show an unknown-publisher warning; do not install a root certificate just to bypass a warning.

```text
mc1271
import io;
import math;
import test;

let total = math.max(0, 25 + 4.5) + (2 + 3 * 4);
test.eq(total, 43.5);
io.print(total);
```

The first line is `mc1271`, then imports, then code. Studio's command box supports `run`, `check`, `test`, `3d`, `clear`, and `help`. To view geometry, open `examples/scene.mc1271` and type `3d`; drag to orbit, scroll to zoom. The CPU viewport handles bounded triangle meshes, not lighting materials, a full GPU game engine, physics or multiplayer.

```powershell
./mc1271.exe run ./examples/score.mc1271
./mc1271.exe test ./examples/score.mc1271
./mc1271.exe scene ./examples/scene.mc1271 ./scene.obj
./mc1271.exe build ./examples/score.mc1271 ./Score.exe
./mc1271.exe build ./examples/score.mc1271 ./Bridged.exe --icon ./picture.any --bridge ./examples/Bridge.cs
```

Building an EXE requires the **.NET 10 SDK**; set `MC1271_DOTNET` if it is not on PATH. Default output is a Windows x64 single-file, self-contained .NET EXE. It embeds the MC1271 script and interpreter, not a native-code compilation of the script. `--framework` creates a smaller single file that needs the .NET runtime. The supported icon payloads are 8-bit RGB/RGBA noninterlaced PNG and PNG-based ICO (up to 256×256), regardless of filename extension. Invalid or unsupported bytes use the defaults. `--bridge` optionally compiles a local, trusted C# file providing `Mc1271Bridge.Transform(string)`. It runs as regular unrestricted C# in the resulting EXE, not inside the MC1271 limits. Do not compile bridges you do not trust. Compiled user projects are unsigned unless separately signed with the owner-selected certificate via `sign.ps1`.

## SDK and optimizer / SDK 与优化

Language limits cover source size, syntax depth, call depth, instruction count, output, generated strings and triangles. Scripts cannot open host files, start processes, or access the network. This is not an OS sandbox. The optimizer folds pure arithmetic and Boolean subexpressions. It preserves error behavior by leaving invalid expressions un-folded and skips programs importing `time`, whose step count is observable. `test FILE` executes optimized and baseline versions, runs script assertions, and compares text and geometry. Reported evaluation steps are not wall-clock benchmarks.

The embedding entry point is `Mc1271.Sdk.Language.Run(source)`; its result exposes `Output`, `Steps`, `FoldedExpressions` and `Scene`. Geometry includes `scene.box(x,y,z,w,h,d)`, `scene.triangle(x1,y1,z1,x2,y2,z2,x3,y3,z3)`, `scene.count()` and `scene.clear()`; a host may export OBJ or render the triangles itself. Additional operations include `math.clamp/floor/ceil/sign`, `text.contains/trim/replace`, `logic.xor`, and `test.eq/ok`.

中文版：编辑器底部输入 `3d` 可以预览立体场景，输入 `test` 可以对照优化前后结果。终端 `build` 生成脚本专属的 Windows EXE。多语言混用首版提供显式 C# 桥接，不会自动执行其它语言或未知文件。

## Build this distribution

Use `pwsh -File ./build.ps1` with .NET 10 SDK. To create Setup, use `pwsh -File ./package.ps1`. Giving `-Thumbprint` signs local artifacts using the matching Authenticode certificate from the current user's Windows certificate store; no key or certificate files are exported. Do not expect another machine to trust a privately issued signer automatically.

[MIT License](LICENSE)
