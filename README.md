# MC1271 Language 0.1.0

MC1271 is an English-syntax, managed scripting language with a checked decimal calculator, a console, a Windows editor, and a C# embedding SDK.

**Download:** `MC1271-Language-0.1.0-Windows-x64.zip` contains the compiled Windows programs. Extract all files. Requires **.NET 10 Desktop Runtime (x64)**. Open `MC1271.Studio.exe` to edit and run MC1271 programs. The editor's F5 key runs the current buffer; the command input accepts `run`, `check`, `clear`, and `help`.

```text
mc1271
import io;
import math;

fn score(base, bonus) {
    return math.max(0, base + bonus);
}

io.print(score(25, 4.5));
```

```powershell
.\mc1271.exe run .\examples\hello.mc1271
.\mc1271.exe check .\examples\hello.mc1271
.\mc1271.exe repl
.\mc1271.exe self-test
```

- First line: exact lowercase `mc1271` (UTF-8 BOM and CRLF accepted). Put all `import module;` lines before declarations or statements. Code identifiers and keywords are ASCII; string values may be Unicode.
- Values are decimal numbers, Booleans and strings. Statements end in semicolons. Supports `let`, assignment, `if/else`, `while`, `fn` and `return`. Conditions must be Boolean. Functions see global variables and their own locals, and return false if they reach the end without a return.
- Standard library: `io.print`, `math.abs/min/max/round`, `text.length/upper/lower`, `time.steps`. `math.round` rounds ties to even. There is no access to the OS shell, network or filesystem from scripts. `check` checks syntax, not all runtime errors.
- Diagnostics include line and column. Arithmetic overflow and division by zero become diagnostics. Source, token count, nesting, instructions, function recursion, generated strings and output are bounded. These limits are not an OS sandbox or a guarantee against every host memory failure.
- Studio has basic coloring for MC1271, C#, JavaScript, TypeScript, Python, Java, C/C++ and JSON. Only MC1271 programs execute inside Studio.
- This is an interpreted release, not a native-code toolchain; no performance comparison to C# is claimed.

## Build and embed / 编译与嵌入

Unzip `MC1271-Language-0.1.0-Source.zip`. From its root run `pwsh -File ./build.ps1` with .NET 10 SDK. This builds and runs the CLI regression suite. For the desktop editor, use Windows. The C# SDK project is `Core/Core.csproj` (assembly `MC1271.Sdk.dll`):

```csharp
using Mc1271.Sdk;

var source = "mc1271\nimport io;\nio.print(0.1 + 0.2);";
Language.Check(source);
RunResult result = Language.Run(source);
Console.WriteLine(result.Output);
```

中文版：第一行必须是 `mc1271`，接着写 `import io;` 等导入，最后用英文关键字编写。Windows 打开 `MC1271.Studio.exe`，按 F5 运行；下方命令框可输入 `run`、`check`、`clear` 或 `help`。其它语言模式只高亮，不执行。需要 Windows x64 的 .NET 10 Desktop Runtime。编辑器和终端都使用同一 SDK。

[MIT License](LICENSE)
