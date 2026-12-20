# MC1271 Language 0.4.0

[**Download Setup.exe**](./MC1271-Languages-0.4.0-Setup.exe) · [Standalone signed MSI](./MC1271-Languages-0.4.0-x64.msi) · [Portable ZIP](./MC1271-Language-0.4.0-Windows-x64.zip) · [Source ZIP](./MC1271-Language-0.4.0-Source.zip)

## Windows setup / 安装与卸载

Open the signed Windows x64 **Setup.exe**. It starts the same signed MSI locally; the standalone MSI remains available for manual or managed deployment. This is an all-users Windows Installer package; Windows requests administrator approval when needed. Default path: `C:\Program Files\MC1271 STUDIO\MC1271 Languages`. The exact drive/path follows Windows' 64-bit Program Files directory. Requires .NET 10 Desktop Runtime x64 for Studio.

Use **Settings → Apps → Installed apps → MC1271 Languages → Uninstall**. Installation/repair/uninstall uses Windows Installer. Product metadata, supported file type and the custom protocol are registered by MSI and removed by its uninstall. The installer does not change PATH, import certificates, uninstall unrelated products, or delete your projects. Open a .mc1271 file with Studio from Windows' Open with picker if you already have a default handler.

## What's new / 新增功能

- **HTTPS URI tools:** `uri.is_https`, `uri.host`, `uri.path`, `uri.normalize`, `uri.escape`. These parse/validate/encode strings only; they do not download or execute anything.
- **Declarative windows:** `ui.title`, `ui.size`, `ui.text`, `ui.link`, `ui.clear`. Open `examples/window.mc1271` in Studio; type `window` in the command box. A declared link opens only after the person clicks and confirms its full HTTPS URL. Paths, credentials in URLs and non-HTTPS schemes are rejected.
- Windows registers `mc1271://help` and `mc1271://tutorial`. They open built-in Studio views only; extra targets, query parameters, arbitrary local file paths and script execution are not allowed. The app does not replace your browser's HTTP or HTTPS handling.
- Existing 0.3 language grammar, optimizer, tests, 3D preview and EXE builds remain. The Windows installer contains compiled Studio, CLI and embed SDK. A basic standalone Console EXE does not render UI models; use Studio/its window command, or your own C# host.

```powershell
./mc1271.exe window ./examples/window.mc1271
./mc1271.exe test ./examples/window.mc1271
```

```text
mc1271
import ui;
import uri;

const site = "https://github.com/p9bp7jjvkz-spec/MC1271-Language";
ui.title("MC1271 Workshop");
ui.size(540, 330);
ui.text("Host: " + uri.host(site));
ui.link("Project homepage", site);
```

The CLI is available from the installation folder, not added to PATH. `build` still needs the .NET 10 SDK. On machines that do not trust the developer certificate chain, Windows may display a publisher warning; do not install a root certificate to bypass it.

## Source / 源码

[EXE installer source](./MC1271-Languages-0.4.0-Setup-Source.zip).

`pwsh -File ./build.ps1` builds the CLI/SDK and Studio and runs regression tests. See `Msi/` for the Windows Installer source. No production certificates or private keys are included.

[MIT License](LICENSE)
