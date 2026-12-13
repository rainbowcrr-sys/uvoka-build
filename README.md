# Uvoka — Builds

Public build & release repository for Uvoka Editor.

Source code lives in a private repository. This repository holds only the CI
workflow; releases are produced on Windows runners and published here.

## Download

Grab `UvokaEditor-windows-x64.zip` and `SHA256SUMS.txt` from Releases.

Inside: `UvokaEditorMVP.exe`, `UvokaSetup.exe` (offline installer shell with
Editor / Hub / Engine tabs), `Install-*.bat` entries, `uvoka.ico` and the
wizard art bitmaps.

Verify before running (PowerShell):

```powershell
$h = (Get-FileHash .\UvokaEditorMVP.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\SHA256SUMS.txt
```

## MVP

Drag the isometric cube, click a color swatch in the Inspector,
`Ctrl+S` saves `cube.uscene`, `Ctrl+O` reopens it. Win32 + GDI, no dependencies.

The format slice (ASCII `UVOK` header, little-endian, version/type/length/reserved)
is documented in the source repository's README.
