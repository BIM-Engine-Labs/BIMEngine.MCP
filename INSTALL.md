# Install and use BIMEngine MCP 1.3.7

[Download Setup for Windows x64](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.7/BIMEngine.Setup.exe) · [Quick start](README.md) · [الشرح بالعربية](README.ar.md)

## Before you start

- Use a Windows x64 PC with .NET Framework 4.8 or later and Revit, AutoCAD or AutoCAD Plant 3D **2027** installed.
- Sign in as the Windows user who runs Autodesk. The add-ins install in that user's profile. The account also needs write access to `C:\bim-engine-labs`.
- The current EXE has **file version 1.3.7.1**. In Explorer, open **Properties → Details** to check. Setup displays the add-in version **1.3.7**. Installation, updates, repair and removal work without PowerShell.
- The EXE is unsigned. Follow your organization's software policy. To verify your download, run the following in **Command Prompt** in the download folder. Compare the result with the SHA-256 value in the [release notes](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.3.7). Stop if it differs.

```bat
certutil -hashfile BIMEngine.Setup.exe SHA256
```

## Install with Setup

1. Save your work and close Revit if changing its add-in. For either CAD add-in, close **AutoCAD**, **Plant 3D** and any running **Core Console** sessions.
2. Run `BIMEngine.Setup.exe`. The EXE includes all three packages and works offline.
3. Choose **Install** for a new add-in or **Update** for an older one. Select only the applications you want. Setup checks for supported 2027 installations.
4. Choose **Review install** or **Review update**. Expand **Installation locations and scope** to check the destinations. Use **Back** to change your selection.
5. Confirm the action. Wait for verification and select **Done**.

<p align="center">
  <img src="images/review.png" width="645" alt="Review install lists each selected application and version before confirmation">
</p>

Open the Autodesk application and review any add-in trust prompt according to your IT policy. Confirm that the **BIMEngine MCP** ribbon panel appears on **Add-Ins** or **Plug-ins**. Setup verifies files. The connection test below confirms that the application loaded the add-in.

## Connect an MCP client

1. Open a test drawing or model. In Plant 3D, open a test project.
2. Choose **BIMEngine MCP → Settings**. For a client on the same computer, select **This computer**. If you change the port or mode, click **Save & Apply**.
3. Check that the service is **Running**. If stopped, close Settings and click **Start Service** on the ribbon. Reopen Settings and use the copy button beside **Endpoint URL**.
4. In your MCP client, add an HTTP server and paste the full URL including `/mcp`. Refresh the tool list or restart the client after saving. Keep Autodesk open while using its tools.

<p align="center">
  <img src="images/connection.png" width="490" alt="Example Revit settings with the local server running on port 8085">
</p>

For clients that use an `mcp_servers` TOML table, add the sections for the applications you use. Edit any existing entries in place to avoid duplicate names. Replace the default addresses if your settings differ.

```toml
[mcp_servers.bimengine-revit]
url = "http://127.0.0.1:8085/mcp"

[mcp_servers.bimengine-autocad]
url = "http://127.0.0.1:8086/mcp"

[mcp_servers.bimengine-plant3d]
url = "http://127.0.0.1:8087/mcp"
```

### Check the connection without editing a document

| Application | First tool to request | Expected response |
| --- | --- | --- |
| Revit | `ce_rvt_doc_list` | The open Revit documents |
| AutoCAD | `ce_cad_doc_list` | The open drawings |
| Plant 3D | `ce_plant_project_active` | The active project or a message that no project is active |

Confirm the correct model or drawing before requesting edits. Use a copy of the project for your first changes.

## Scripts and network access

**Script execution** defaults to On. A script can run with your Windows permissions. Connect only clients you trust. Each product remembers its own switch and policy.

- **Stop Scripts** turns off script execution across restarts. **Start Scripts** enables it again.
- **Native First** prioritizes built-in tools. A script request must explain the missing capability.
- **Native Only** limits the client to built-in tools. **Unrestricted** allows script requests when script execution is enabled.

The optional Windows dialog worker runs as a separate .NET process.

**This computer** uses a local endpoint without a key. For a client on another machine, select **Local network (LAN)**, choose the appropriate adapter and save. Copy the displayed LAN address and use **Copy LAN key**. Configure your client to send `Authorization: Bearer <key>` on every request. Keep the key in your client's secret store. **Reset key** invalidates the old key for future requests.

Each key belongs to one product and Windows account. Never put keys in URLs, screenshots, logs or issue reports. HTTP is unencrypted. Use a protected private network or an encrypted tunnel and keep the endpoint off the public internet.

## Maintenance

Keep the EXE or download it again. This version uses Setup for maintenance and does not register a Windows Installed apps entry.

| Goal | In Setup |
| --- | --- |
| Check for a release | Click **Check for updates**. If a newer version is available, open the release page and download the new EXE. The add-ins do not check GitHub in the background. |
| Upgrade | Open the new EXE and choose **Update**. Select the installed products to update and confirm. Recheck the [client changes](#client-changes-in-130). |
| Restore missing or damaged files | Choose **Repair** and select the affected add-in. |
| Remove one product | Choose **Uninstall**, select the product and review. Settings, scripts and backups are retained. |

## Manual installation

Download the [individual ZIP for your application](README.md#manual-downloads). Close the affected hosts, back up existing BIMEngine entries and extract the ZIP to a fresh folder. Follow its `INSTALL.txt`. Keep the folder structure intact, including the bundled DLLs, runtimes and Engines files.

| Product | Copy | Destination |
| --- | --- | --- |
| Revit | `BIMEngine.Revit.MCP.addin` and the `BIMEngine.Revit.MCP` folder | `%APPDATA%\Autodesk\Revit\Addins\2027` |
| AutoCAD | `BIMEngine.AutoCAD.MCP.bundle` | `%APPDATA%\Autodesk\ApplicationPlugins` |
| Plant 3D | `BIMEngine.Plant3D.MCP.bundle` | `%APPDATA%\Autodesk\ApplicationPlugins` |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| “Running scripts is disabled” mentions `Setup.ps1` | Download Setup again and check file version **1.3.7.1**. Leave the Windows execution policy unchanged. |
| Windows blocks the EXE | Ask IT to review the unsigned file and its SHA-256. |
| No product detected | Check the Autodesk version and installation path. Use the product ZIP for a custom location if needed. |
| Product is greyed out | **Up to date** means this version is already installed. Use **Repair** only if files need restoring. |
| No ribbon panel | Check that the correct user installed the add-in, then check the manual paths above and the host's trust prompts. |
| Connection fails | Use the current URL from Settings, confirm **Running** and refresh your client. If a port is occupied, choose a free one and save. |
| LAN request returns 401 | Copy the key again from the correct application and account. Check the bearer header and the selected adapter. |
| File in use or access denied | Close affected hosts. Ask IT to check write access to the profile and data folder. |
| Recovery required | Preserve the pending record, logs and backup folder. Stop further changes and seek support. |

Settings, scripts and logs live under `C:\bim-engine-labs`. Look for `Installer\<user SID>\Install.log` and the backup location reported by Setup. Backups normally live under `Backups`. With a redirected profile, they can be under `%APPDATA%\BIMEngine\Backups`.

[Open an issue](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues/new) with the host and file versions, expected behavior and steps using a test project. Remove credentials, private project details and personal paths.

## Client changes in 1.3.7

- In Plant 3D, direct `ce_cad_block_create` and `ce_cad_hatch_create` requests with `dryRun=true` preserve the drawing's previous modified state in an ordinary DWG with no project open. Existing unsaved work still needs saving.
- The add-in restores the prior DBMOD value for a simple copy of a single plain line or circle. The native handle counter can still advance. More complex block creation and hatch previews use temporary copies of the selected geometry.
- This behavior excludes batches, unknown drawing contexts and Plant projects. A trusted C# rollback trial can leave the drawing marked modified. Successful trials report `dbmodBefore` and `dbmodAfter` when available. Inspect the drawing before closing. A flag alone cannot confirm rollback or changes to project data.

## Client changes in 1.3.6

- In automatic AutoCAD and Plant 3D C# scripts, use `OpenObject(id, OpenMode.ForWrite)` to check ownership, erased IDs and write access. Avoid `UpgradeOpen` and `DowngradeOpen`. Leave the supplied transaction and database open. In a side database, open the object through its own transaction.
- Keep draw-order changes separate from scripts that both erase entities and create associative hatches from boundary IDs. Keep live boundaries intact. A rollback trial still runs native cleanup.
- A queued or running CAD script can cause an immediate `script_still_running` response. Inspect `ce_cad_script_status_get` with the active document ID or `ce_plant_script_status_get` with the full drawing path in `drawingPath`. A pending checkpoint may mean the script is active or interrupted. Inspect the model and backups before retrying. There is no automatic replay or drawing restore.
- In all three products, return plain data. Copy each nested query to an array or list before closing its transaction. Avoid computed properties and raw Autodesk objects. Page results within 100,000 total entries and 8 MiB. The nesting limit is 16 for Revit and 32 for CAD.
- Scripts still run with your privileges. Preflight checks cover selected C# expressions. They cannot rule out all native failures. Keep scripts disabled when not needed.

## Client changes in 1.3.5

In AutoCAD 2027, you can link each extension origin of a linear or aligned dimension to a separate feature in Model space. Keep both source features visible. Use a copy of the drawing to test the workflow.

1. Get the active session ID with `ce_cad_doc_list`. Run `ce_cad_dimension_associativity_get` with `handle` and `details=true`, or use `handles`, `space`, `layer`, `offset` and `limit` to inspect a page. Supply `tolerance` in drawing units to see nearby candidates. Review any ambiguous points before selecting a reference.
2. Preview `ce_cad_dimension_reassociate` with `request.anchors`. Set each anchor's `point` to 1 or 2 and supply `entityHandle` and `feature`. Use a zero-based `index` for a polyline vertex and list nested block instances in `blockPath` from outermost to innermost. Omit a healthy point to keep it. The existing LINE workflow still accepts `handle` and `sourceHandle` together.
3. Compare the proposed measurement and printed value. To apply, repeat the same request with `request.previewToken` from the preview and top-level `dryRun=false`. Preview again if the drawing or references change. New linear and aligned dimensions accept the same anchors. In a creation batch, place anchors in each item's `args` and use one token for the batch.
4. After editing geometry through the API, use `ce_cad_regen` with `request.associativeDimensions=true` to refresh existing associations across the drawing. Verify the measurement with `ce_cad_dimension_get`. External and cross-space references are outside the supported repair scope.

## Client changes in 1.3.4

Revit 2027 now builds a concrete `MultiFlight` stair in stages. It recalculates elevations before creating the runs and splits both railings at the landings. Three and four flights were tested through MCP, including a save and reopen. Check other flight counts and railing types on a copy first.

1. Run `ce_rvt_stair_plan`. Review the dimensions and `calculated.railing`. To choose a specific loaded type, pass `railingTypeId`. Use a continuous top rail without extensions or additional handrails. When omitted, the planner prefers a compatible default and otherwise selects a compatible type by ID.
2. Pass the current `designHash` as `expectedDesignHash` to `ce_rvt_stair_create` with the same design, the exact document and `dryRun=false`. Plan again after changing a type, level or dimension.
3. Check `ce_rvt_stair_get` with `includeGeometry=true` and review `railingDetails`. Verify connections with `ce_rvt_stair_validate`. If a warning prevents creation, check the rollback result and inspect the model before retrying.

The railing paths are inset 40 mm from each run edge. Gross run width differs from clear width. Check the actual clearances, headroom and adjoining construction in your project.

## Client changes in 1.3.3

AutoCAD and Plant 3D now select a matching landscape sheet for supported single-page PDF exports. The original print scale, clip and origin stay in place. Check `landscape.applied` in the plot result. Set `request.autoLandscape=false` to keep the original PDF rotation. An unavailable matching size or unsupported PDF structure keeps the original page.

For mixed Arabic and Latin engineering labels in PDFium, set `request.pdfiumSearch=true` in `ce_cad_plot_pdf` or `ce_cad_pdf_export`. The option is off by default because some viewers may reorder text on copy or highlight another part of the label. Re-export old sheets to use the new behavior. A PDF with no detectable marks or an unexpected requested scale fails validation. Review the output before issuing drawings.

In Revit, request `includeHandoff=true` in `ce_rvt_sheet_layout_audit`. A viewport with no usable affine projection has an empty `transforms` array and a `projectionUnavailableReason`. Do not map coordinates with a missing or ambiguous transform. For batch edits check `outcome` and `idScope` before using any returned IDs.

In 1.3.3, overlapping sketch lines and discontinuous railings could prevent MultiFlight creation. Update to 1.3.4 and generate a fresh plan.

## Client changes in 1.3.2

AutoCAD 2027 adds `ce_cad_flatshot_create` for static 2D views of selected model-space solids, surfaces, closed faceted meshes and local blocks. It works with scripts disabled under Native Only. Restart AutoCAD and reconnect your MCP client after an update. Search for `FLATSHOT` with `ce_cad_tool_search`, then request the schema and example from `ce_cad_tool_examples_get`.

Use the active drawing's session ID and replace the example handle with a source handle from that drawing.

```json
{
  "document": "<session ID>",
  "dryRun": true,
  "request": {
    "sourceHandles": ["A1"],
    "views": [{ "direction": "front" }, { "direction": "top" }],
    "origin": [3000, 0, 0],
    "spacing": 100
  }
}
```

Preview is the default. Check dimensions, placement and warnings. Set `dryRun` to `false` to create all views in a single operation. Existing blocks are protected. Inspect tangencies, intersections and hidden edges before sharing a drawing. Separate incompatible nonuniform block scales into independent requests.

## Client changes in 1.3.1

- Plant batches that stop after an error return isError=true, success=false and error.code=batch_partial. Inspect error.details.receipts, stoppedAt and skipped. If the code is batch_in_doubt, verify the actual drawing and project before taking any action. Save operationId before submitting a write.
- Treat a null verification field in _meta["bimengine.io/verification"] as unknown. A commit is distinct from readback or content validation.
- For valve reconciliation, preview the exact duplicate again after moving or reconnecting it. Local worksharing still supports a limited set of edits.
- A prompt in AutoLISP can outlast the response timeout. Resolve it in the editor and inspect the drawing before submitting another write.
- Read the input schema for detailed constraints and examples. Use a complete matching package for each product. AutoCAD and Plant now include BIMEngine.CadHost.

## Client changes in 1.3.0

- Call ce_rvt_doc_list on the intended endpoint. Pass the returned documentId as document when supported. Refresh it after closing the file or restarting Revit. Some tools now default to preview and require an explicit document and dryRun=false for changes. Unknown Revit arguments are rejected.
- Workshared Revit edits remain limited. Check ownership first. Never repeat an operation after a failed post-commit check without inspecting the model.
- Poll ce_cad_render_status_get with the original document and jobId. The editor may remain busy while rendering.
- For ce_plant_pid_mapping_set, preview the rules and supply expectedHash with the unchanged rules in the same project session. If a batch reports partial, inspect the completed steps before continuing.
- The optional BIMEngine-Tools header accepts discover or a tool prefix on tools/list. Omit it for the full catalog. Only use BIMEngine-Response with compact if your client consumes structuredContent.
- Try these changes on copies first. Keep the previous setup and back up settings, scripts and custom content before upgrading.
