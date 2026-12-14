# BIMEngine MCP

Connect an MCP client to **Revit 2027**, **AutoCAD 2027** and **AutoCAD Plant 3D 2027** on Windows x64. Each add-in runs inside its Autodesk application. You can install one product or any combination of the three.

[Download the latest release](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/latest) · [Installation guide](INSTALL.md) · [Report a problem](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues)

## Get started

1. Close the Autodesk applications you plan to update. Download [Install-BIMEngine.ps1](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/latest/download/Install-BIMEngine.ps1) from the latest release. Review the script and the checksums before running it.
2. In a PowerShell window opened in the download folder, run `.\Install-BIMEngine.ps1`. Choose the detected products or select individual products. You can also install manually using the ZIP files and their `INSTALL.txt` instructions.
3. Start the application. Find **BIMEngine MCP** on the Add-ins or Plug-ins tab and open **Settings**. Copy the endpoint into your MCP client.

| Application | Default endpoint | First check |
| --- | --- | --- |
| Revit | `http://127.0.0.1:8085/mcp` | `ce_rvt_doc_list` |
| AutoCAD | `http://127.0.0.1:8086/mcp` | `ce_cad_doc_list` |
| Plant 3D | `http://127.0.0.1:8087/mcp` | `ce_plant_project_active` |

## Before you connect

The default **This computer** mode is local to the host. Local clients do not need a key. Only connect clients you trust. **Script execution starts enabled at every launch** and allows code to run with your Windows permissions. Use **Stop Scripts** for the current session when you do not need this capability.

For **Local network (LAN)**, use **Copy LAN key** and configure your client to send `Authorization: Bearer <key>` on each request. This key is specific to the product and Windows account. **Reset key** revokes the previous key for future requests. Never share keys in URLs, logs or issue reports. The listener uses plain HTTP. Keep it on a protected private network or encrypted tunnel and do not expose it to the internet.

## Support

Include the add-in version, host version, expected behavior and steps using a test model. Remove credentials, project data and identifying paths. This repository distributes compiled plugins, setup utilities and documentation. The automatically generated source archives contain the documentation repository. Get the installation packages from the release assets.
