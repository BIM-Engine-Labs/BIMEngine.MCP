# BIMEngine MCP

Connect an MCP client to **Revit 2027**, **AutoCAD 2027** and **AutoCAD Plant 3D 2027** on Windows x64. Each add-in runs inside its Autodesk application. You can install one product or any combination of the three.

[Download the latest release](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/latest) · [Installation guide](INSTALL.md) · [Report a problem](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues)

## Get started

1. Download [BIMEngine.Setup.exe](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/latest/download/BIMEngine.Setup.exe) and check its SHA-256 against `SHA256SUMS.txt` from the same release. The installer is unsigned. Follow your organization's software policy.
2. Save your work and close the affected applications. Run Setup as the Windows user who will use the add-ins. Choose **Install** for new add-ins or **Update** for previous versions. Review the selected applications and confirm. The EXE includes all three offline packages.
3. Start the application. Find **BIMEngine MCP** on the Add-ins or Plug-ins tab and open **Settings**. Copy the endpoint into your MCP client.

| Application | Default endpoint | First check |
| --- | --- | --- |
| Revit | `http://127.0.0.1:8085/mcp` | `ce_rvt_doc_list` |
| AutoCAD | `http://127.0.0.1:8086/mcp` | `ce_cad_doc_list` |
| Plant 3D | `http://127.0.0.1:8087/mcp` | `ce_plant_project_active` |

## Before you connect

The default **This computer** mode is local to the host. Local clients do not need a key. Only connect clients you trust. Script execution defaults to On and allows code to run with your Windows permissions. **Stop Scripts** keeps it off across restarts until you choose **Start Scripts**. Each product remembers its own switch and script policy.

For **Local network (LAN)**, use **Copy LAN key** and configure your client to send `Authorization: Bearer <key>` on each request. This key is specific to the product and Windows account. **Reset key** revokes the previous key for future requests. Never share keys in URLs, logs or issue reports. The listener uses plain HTTP. Keep it on a protected private network or encrypted tunnel and do not expose it to the internet.

## Support

Include the add-in version, host version, expected behavior and steps using a test model. Remove credentials, project data and identifying paths. This repository distributes compiled plugins, setup utilities and documentation. The automatically generated source archives contain the documentation repository. Get the installation packages from the release assets.
