# Uvoka — Builds

Public build and release repository for **Uvoka Editor**.

Source lives in a private repository; this repository holds only the CI
workflow. Every release is built on a Windows runner and published here.

## Download (Releases)

| File | What it is |
|---|---|
| `UvokaEditor-Setup.exe` | Standard Windows setup (Inno Setup 6) |
| `UvokaEditor.msi` | Standard Windows Installer package (WiX v4) |
| `UvokaEditor-portable.zip` | Self-contained win-x64 payload |

Both installers are offline: the payload is self-contained .NET, so no runtime
download is required. Verify with `SHA256SUMS.txt` before installing
(PowerShell: `Get-FileHash .\UvokaEditor.msi -Algorithm SHA256`).

## Editor

C# / WPF, Windows native. Custom dark-first design, command palette (Ctrl+K),
Structure / Canvas / Properties columns, field-level undo/redo, UVOK v2 scenes.

Hub and Engine are not part of this release.
