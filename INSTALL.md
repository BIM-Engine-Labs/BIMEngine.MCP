# Install and maintain BIMEngine MCP

Use Windows x64 with the relevant Autodesk 2027 products. The installer targets the current Windows user. Run it under the account that uses Autodesk. Save your work and close the affected hosts before changing their add-ins.

## Choose a package

- **Online** — Download `Install-BIMEngine.ps1`. It fetches only the selected packages for its own release and verifies embedded SHA-256 hashes. Get a new installer for each new version.
- **Offline** — Extract the complete `BIMEngine.MCP-2027-Offline-<version>.zip` into a new folder. Keep the inner ZIP files intact and run the installer there with `-Offline`.
- **Manual** — Extract an individual product ZIP and follow its `INSTALL.txt`. Back up the existing BIMEngine entries first. The automatic GitHub source archives do not contain the plugins.

Compare the output of `Get-FileHash .\Install-BIMEngine.ps1 -Algorithm SHA256` with the release's `SHA256SUMS.txt`. The initial PowerShell release is unsigned. Follow your organization's execution policy. If scripts are restricted, use the individual packages or ask your IT administrator to review the installer.

## PowerShell examples

Windows PowerShell 5.1 and PowerShell 7 on Windows x64 are supported. Use the menu or pass an action. You can preview changes with `-WhatIf`.

```powershell
.\Install-BIMEngine.ps1 -Action Status
.\Install-BIMEngine.ps1 -Action Install -Products Revit,Plant3D
.\Install-BIMEngine.ps1 -Action Install -Offline
.\Install-BIMEngine.ps1 -Action Check
.\Install-BIMEngine.ps1 -Action Update -Products AutoCAD
.\Install-BIMEngine.ps1 -Action Repair -Products Plant3D
.\Install-BIMEngine.ps1 -Action Uninstall -Products Revit
```

**Check** queries the latest published version. **Install** and **Update** use the version pinned in the downloaded installer. **Repair** replaces the selected plugin files. **Uninstall** removes selected BIMEngine entries and retains your settings, scripts and a backup. If a replacement fails, the installer attempts to restore earlier files in reverse order. A backup is not a substitute for your own project backups.

## Locations

| Product | Destination relative to `%APPDATA%` |
| --- | --- |
| Revit | `Autodesk\Revit\Addins\2027\BIMEngine.Revit.MCP.addin` and the adjacent `BIMEngine.Revit.MCP` folder |
| AutoCAD | `Autodesk\ApplicationPlugins\BIMEngine.AutoCAD.MCP.bundle` |
| Plant 3D | `Autodesk\ApplicationPlugins\BIMEngine.Plant3D.MCP.bundle` |

Settings, scripts, logs and installer files live under `C:\bim-engine-labs`. The installer keeps a per-user cache and inventory under `Installer` and recovery copies under `Backups`. Your account needs write access to the data location. Ask your administrator for a private, writable folder there if needed.

## Troubleshooting

- **No products detected** — Check that you have the 2027 release. For a custom installation, follow the product ZIP's manual instructions.
- **Address already in use** — Select a free port in Settings, save, and update your client with the new endpoint.
- **Unauthorized on LAN** — Copy the key from the correct application and Windows user. Send it as a bearer token. Do not put it in the endpoint URL.
- **Host is open or a file is locked** — Save and close all instances of the affected program. AutoCAD and Plant share the same executable. Retry when both are closed.
- **Checksum mismatch** — Download a fresh installer and ZIP files from the same release. Keep each version in a separate directory.

See [connection and script safety](README.md#before-you-connect) before enabling LAN access.
