# BIMEngine MCP

Control **Revit 2027**, **AutoCAD 2027** and **AutoCAD Plant 3D 2027** from an MCP client. Each add-in runs inside its Autodesk application. Start by asking your client which model, drawing or project is open.

**[Download BIMEngine.Setup.exe · Windows x64 · 44.9 MB](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.2.1/BIMEngine.Setup.exe)**

[العربية](README.ar.md) · [Installation guide](INSTALL.md) · [Release notes and checksums](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.2.1)

## What changed in v1.2.1

The updated installer runs without PowerShell and includes all three add-ins for offline installation. If you saw “running scripts is disabled” when launching Setup, download the EXE again. The new file version is **1.2.1.1**. The add-ins remain at **1.2.1**, so a working installation needs no changes.

## Install

Use Windows x64 with .NET Framework 4.8 or later and at least one supported Autodesk 2027 application. Setup is unsigned. Check the [SHA-256 digest](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.2.1) and follow your organization's software policy.

1. Save your work and close the applications you want to update. Close **both** AutoCAD and Plant 3D for either CAD add-in.
2. Run the EXE as the Windows user who runs Autodesk. Select the products you need, choose **Review install**, then **Install**. For an older version, choose **Update**.
3. Open your Autodesk application and a test document. Find **BIMEngine MCP** on the **Add-Ins** or **Plug-ins** tab.

<p align="center">
  <img src="images/setup.png" width="670" alt="Setup showing add-in selection for Revit, AutoCAD and Plant 3D 2027">
</p>

## Connect your first client

Open **Settings** on the BIMEngine MCP ribbon panel. Keep **This computer** selected. If the service is stopped, use **Start Service** on the ribbon. Copy **Endpoint URL** with the button beside it and add it as an HTTP MCP server in your client. Keep the Autodesk application open.

| Application | Default local URL | Ask your client |
| --- | --- | --- |
| Revit | `http://127.0.0.1:8085/mcp` | “List the open Revit documents.” |
| AutoCAD | `http://127.0.0.1:8086/mcp` | “Which drawings are open in AutoCAD?” |
| Plant 3D | `http://127.0.0.1:8087/mcp` | “Show the active Plant 3D project.” |

<p align="center">
  <img src="images/connection.png" width="510" alt="Revit connection settings showing Running, the local endpoint, the copy button and Native First">
</p>

The screenshot uses an example Revit session. If you changed the port, use the address displayed in **Settings**. See [client configuration and first checks](INSTALL.md#connect-an-mcp-client).

**Only connect trusted clients.** Script execution is on by default and uses your Windows permissions. Select **Stop Scripts** on the ribbon to keep it off across restarts. Review [script policies and LAN access](INSTALL.md#scripts-and-network-access) before enabling remote access.

## Manual downloads

Most users only need the EXE. For manual deployment, choose one ZIP and follow its `INSTALL.txt`.

[Revit ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.2.1/BIMEngine.Revit.MCP-2027-1.2.1.zip) · [AutoCAD ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.2.1/BIMEngine.AutoCAD.MCP-2027-1.2.1.zip) · [Plant 3D ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.2.1/BIMEngine.Plant3D.MCP-2027-1.2.1.zip)

GitHub's **Source code** archives contain this public documentation. Use the files linked above to install the add-ins.

[Update, repair or remove](INSTALL.md#maintenance) · [Troubleshooting](INSTALL.md#troubleshooting) · [Report an issue](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues)
