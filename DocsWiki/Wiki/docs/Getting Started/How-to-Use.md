# How to Use Docs Wiki

> **Security: Do not save sensitive information.** Never store passwords, API keys, tokens, private keys, patient or customer information, or confidential company data. Review recordings, screenshots, and MHT files before publishing.

## Browse and search

1. Open the IIS wiki URL. Documentation loads automatically from `navigation.json`.
2. Expand folders on the left and select a page.
3. Search filenames and document text using the sidebar search box.
4. For local editing, select **Open Local Folder** and choose the `docs` folder.

## Create and edit

1. Select **New Markdown page** to create a `.md` document in a local folder.
2. Select a page and click **Edit**.
3. Use Visual editor for formatting or Source for Markdown.
4. Review the preview and click **Save**. IIS itself is read-only without a backend.

## Record screen, microphone and shared audio

1. Open a local documentation folder, then select the Markdown page that should contain the recording.
2. Click **Record Screen**. Top Right Menu
3. Choose the destination folder and a `.webm` filename.
4. Optionally enable **Capture shared tab/system audio** and/or **Capture microphone**.
5. Click **Start**, choose a tab/window/screen in the browser permission dialog, then **Stop**.
6. Review playback, then click **Save and embed**.
7. Publish the updated Markdown page and WebM file to IIS when ready.

The browser may not offer system audio for every screen/window or operating system. Screen sharing requires HTTPS or localhost, plus user permission.

## Recording troubleshooting

- **Start fails:** Use a supported Chrome or Edge secure context (`https://` or `http://localhost`), check browser policies and sharing permission.
- **No shared audio:** Enable the option before Start and check the audio checkbox in the browser's sharing prompt. Try sharing a browser tab.
- **No microphone:** Check browser microphone permissions, Windows microphone privacy settings, and input device.
- **Black screen:** Choose another source; protected/DRM content may not be capturable.
- **Save fails:** Open a writable local folder and check disk space and filename.
- **Video doesn't play:** Check the relative WebM path and IIS MIME mapping `.webm` = `video/webm`.
- **Long recording fails:** Record shorter clips to reduce browser memory usage.

## Mermaid diagrams

Edit in Markdown source mode:

```mermaid
flowchart TD
  A[Draft] --> B[Review] --> C[Publish]
```

## Snipping Tool (Snippy)

1. Press **Win + Shift + S**, select an area/window and save the capture as PNG.
2. Put it in the documentation folder and reference it with `![Screenshot](Screenshot.png)`.
3. Remove sensitive information before publishing.

## Windows Steps Recorder

1. If available, press **Win + R**, enter `psr.exe`, then Start Record.
2. Perform the steps, Stop Record, save the ZIP, and extract the `.mht` report.
3. Copy the MHT to the documentation folder and refresh the wiki.
4. Back up MHT files before editing. Steps Recorder is deprecated and may not be available.

## Update navigation.json on IIS

1. Edit `Wiki/navigation.json`.
2. Under `items`, add the folder and filenames. Use paths relative to `docs/`.
3. Copy the matching files into `Wiki/docs/<folder>/`.
4. Refresh the browser with **Ctrl + F5**.

```json
{
  "title": "Docs Wiki",
  "items": [
    { "folder": "Getting Started", "files": ["How-to-Use.md", "Sample-Screen-Recording.md"] }
  ]
}
```
# Insert Code examples

## Azure CLI example

```powershell
az account show --output table
```

## PowerShell example

```powershell
Get-Date; Get-Location
```

## Bicep example

```bicep
param location string = resourceGroup().location
resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'replace-with-unique-name'
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

## Mermaid example

```mermaid
flowchart TD
  A[Azure DevOps] --> B[Build] --> C[Deploy] --> D[IIS]
```

## Table example

| Name       | Role                  | Department    | Status |
|------------|-----------------------|---------------|--------|
| John Smith | Security Engineer     | IT Security   | Active |
| Jane Doe   | Systems Administrator | Infrastructure| Active |
| Mark Brown | Network Engineer      | Networking    | Inactive |
| Sarah Lee  | Cloud Architect       | Cloud         | Active |


> Replace all placeholders. Never paste credentials, access tokens or sensitive production data into documentation.


Removing a file from navigation **does not** prevent direct access to it on IIS. Apply appropriate IIS permissions.
