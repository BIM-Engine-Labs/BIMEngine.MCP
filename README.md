# BIMEngine MCP

Control **Revit 2027**, **AutoCAD 2027** and **AutoCAD Plant 3D 2027** from an MCP client. Each add-in runs inside its Autodesk application. Start by asking your client which model, drawing or project is open.

**[Download BIMEngine.Setup.exe · Windows x64](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Setup.exe)**

[العربية](README.ar.md) · [Installation guide](INSTALL.md) · [Release notes and checksums](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.3.3)

## What changed in v1.3.3

AutoCAD and Plant 3D keep the drawing in place when exporting a matching landscape PDF. Arabic search now recognizes lam-alef forms. For mixed Arabic and Latin labels in PDFium, enable `pdfiumSearch`. Revit sheet audits report which views cannot map model coordinates to paper. MultiFlight stair creation remains experimental.

**Setup 1.3.3.1** installs all three add-ins offline without PowerShell. Choose **Update** for an existing installation. Review the [changes for MCP clients](INSTALL.md#client-changes-in-133) before running saved workflows.

## Install

Use Windows x64 with .NET Framework 4.8 or later and at least one supported Autodesk 2027 application. Setup is unsigned. Check the [SHA-256 digest](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.3.3) and follow your organization's software policy.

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

[Revit ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Revit.MCP-2027-1.3.3.zip) · [AutoCAD ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.AutoCAD.MCP-2027-1.3.3.zip) · [Plant 3D ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Plant3D.MCP-2027-1.3.3.zip)

GitHub's **Source code** archives contain this public documentation. Use the files linked above to install the add-ins.

[Update, repair or remove](INSTALL.md#maintenance) · [Troubleshooting](INSTALL.md#troubleshooting) · [Report an issue](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues)
