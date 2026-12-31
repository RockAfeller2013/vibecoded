# Get Started with Docs Wiki

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/05822d64-1338-4acf-bac8-8f40d853b67d" />

Your documentation. Your computer. Your control. No server. No database. No subscriptions. Just open, document and save.

Getting started is simple. Download and save the Docs Wiki folder anywhere on your computer, then open index.html in your preferred web browser.

- Open Docs Wiki – Launch index.html in your browser.

- Connect your documentation – Click Open Local Folder in the top-right corner and select your local docs folder.

- Create and edit documentation – Write, edit and organise your documentation using Markdown files directly on your computer.

- Add Screen Capture - Add step-by-step instructions – Upload Windows Steps Recorder files or use the built-in Record feature in the top-right corner to capture your screen and turn your actions into visual instructions.

- Document as you work - Create technical guides, IT procedures, troubleshooting instructions and knowledge-base articles with screenshots and step-by-step recordings. 
# Introduction

A frontend-only documentation wiki. It displays Markdown, MHT and video files in the browser, with no backend or build step.

> **Warning:** A GitHub Pages site from a public repository is visible to everyone, and so are the repository files. Never commit passwords, keys, tokens, patient or customer data, or confidential company information. Check screenshots, recordings and MHT files before you push them.

<img width="1426" height="511" alt="image" src="https://github.com/user-attachments/assets/66f29634-0efd-4e85-9b6b-b51e799888f2" />


## Features

- Markdown pages with Mermaid diagrams
- Visual (Quill) and source editing
- Sidebar search across filenames and page text
- MHT viewing and conversion (experimental)
- WebM/MP4 playback
- Screen recorder with optional shared audio and microphone
- Dark mode

## Project structure

```text
.
├── index.html
├── navigation.json          # Menu for the published site
├── README.md
├── .nojekyll                # Keeps GitHub from converting .md files
├── css/wiki.css
├── js/app.js
├── js/mht.js
└── docs/
    └── Getting Started/
        ├── How-to-Use.md
        ├── Sample-Screen-Recording.md
        └── Sample-Recording.webm
```

`Sample-Recording.webm` is a synthetic demo clip, not a real screen capture.

## Run locally

Simply Save the Wiki Folder on your Computer then open the index.html inside a browser, then click Open Local Folder, top right.

Or you can move it to a NAS with WWWW enabled or run a local web server.

From the folder that contains `index.html` (requires Python 3):

```bash
python -m http.server 8000
```

Open <http://localhost:8000> in Chrome or Edge. Opening `index.html` by double-clicking it will not load the menu.

## Publish to GitHub Pages

Extract the ZIP first. `index.html` must be at the **top level** of the repository, so upload what is *inside* `Wiki/`, not the `Wiki` folder itself.

Use **Option A or Option B**, then follow **Turn on GitHub Pages**.

### Option A: GitHub website (drag and drop)

1. Sign in to GitHub and select **+** > **New repository**.
2. Enter a name (for example `docs-wiki`), choose **Public**, tick **Add a README file**, and select **Create repository**.
3. Select **Add file** > **Upload files**.
4. Open your `Wiki` folder, select everything inside it, and drag it onto the page. This replaces the starter README with this one.
5. Select **Commit changes**.
6. If `.nojekyll` is not in the file list (hidden files can be skipped), select **Add file** > **Create new file**, name it `.nojekyll`, leave it empty, and commit.
7. Check that the repository's first page shows `index.html`, `navigation.json`, `css`, `js` and `docs`.

### Option B: Git command line

1. On GitHub, create a **Public** repository. Do **not** add a README, licence or `.gitignore`.
2. Open a terminal inside the `Wiki` folder.
3. Check that `.nojekyll` is there (it is a hidden file). If it is missing, create it.

   Windows PowerShell:

   ```powershell
   New-Item .nojekyll -ItemType File
   ```

   macOS or Linux:

   ```bash
   touch .nojekyll
   ```

4. Commit and push, replacing `YOUR-USERNAME` and `YOUR-REPO`:

   ```bash
   git init
   git add .
   git commit -m "Initial Docs Wiki"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

If Git asks who you are, run these with your own details, then repeat the commit and the commands after it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Turn on GitHub Pages

1. In the repository, open **Settings** > **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then select **Save**.
4. Wait a few minutes, then open `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

> Choose **/ (root)**, not **/docs**. The `docs` folder here holds wiki content, not the website.

### Why `.nojekyll`?

GitHub Pages normally processes files with Jekyll, which can turn `.md` files into HTML pages. This wiki needs the original Markdown files, and `.nojekyll` turns that processing off.

## Add or update pages

The published site cannot save changes back to GitHub.

1. Add or edit files under `docs/<folder>/`.
2. Add new folders and filenames to `navigation.json`. Names are case-sensitive.
3. Commit and push, or upload through the website.

To edit with the wiki itself, select **Open Local Folder**, choose the `docs` folder of your local copy, edit and save, then push the changes. For a new recording, commit both the `.webm` file and the updated page.

## Troubleshooting

| Problem | Check |
|---|---|
| Site shows 404 | `index.html` is at the top level, Pages uses `main` and `/ (root)`, and deployment has finished |
| "Unable to load page" | The names in `navigation.json` match exactly, and `.nojekyll` exists |
| Old content appears | Wait for deployment, then hard refresh (Ctrl+F5, or Cmd+Shift+R on macOS) |
| Styles or editor missing | Your network allows `cdn.jsdelivr.net` |
| Cannot open folder or record | Use Chrome or Edge over HTTPS or localhost, and allow the permissions |

## Limitations

- No server-side saving or authentication.
- Internet access is needed for Bootstrap, Quill, Marked, DOMPurify, Turndown and Mermaid.
- The local folder view reads files up to two folder levels deep.
- System audio support depends on the browser, operating system and shared source.
- Back up MHT files before editing them.

## Hosting on IIS instead

Enable Static Content, set `index.html` as the default document, and add MIME types as needed: `.md` = `text/markdown`, `.webm` = `video/webm`, `.mht` and `.mhtml` = `message/rfc822`.
