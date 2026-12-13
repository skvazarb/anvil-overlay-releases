# Anvil Overlay

Windows installer downloads for the Anvil Empires desktop overlay.

## Installation

1. Open the [latest release](https://github.com/skvazarb/anvil-overlay-releases/releases/latest).
2. Download the Windows x64 setup executable and its matching `.sha256` file.
3. Quit any running copy of Anvil Overlay from the system tray before running the installer.

Check the release notes for the server used by each build and its signing status. Updates are installed manually.

## Verify the download

Open PowerShell in the folder containing both files. Use the actual filename of the installer you downloaded.

```powershell
$installer = 'anvil-overlay_0.1.2_x64-setup.exe'
$expected = (Get-Content -LiteralPath "$installer.sha256" -Raw).Split(' ')[0]
$actual = (Get-FileHash -LiteralPath $installer -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch' }
Write-Output 'SHA-256 matches'
```
