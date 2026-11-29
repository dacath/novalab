# NOVALAB

Static software hub for GitHub Pages.

## Publish
1. Create a GitHub repository named `novalab` (or any name you prefer).
2. Upload the contents of this folder to the repository root.
3. In Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish.

Workspace card downloads the bundled installer `downloads/WORKSPACE_Setup_1.9.exe` and links to its intro page `apps/workspace/index.html`.

## Add an app
Add a new card in `index.html` with `data-category` and `data-search`, and put the app or download in its folder. Categories currently used: `office`, `education`, `games`, `utilities`.
