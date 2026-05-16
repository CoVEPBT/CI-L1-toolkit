# Continuous Improvement Toolkit (Level 1)

Static toolkit hosted on **GitHub Pages**, embedded into SharePoint via the
**Embed** web part.

## Folder structure

```
CI-L1-toolkit/
├── index.html                       ← Toolkit landing page (lists all trees)
├── tools/
│   ├── dt-landing/
│   │   └── index.html               ← "Continuous Improvement at CoVE"
│   ├── dt-sponsor/
│   │   └── index.html               ← "Sponsoring an improvement"
│   └── dt-toolkit/
│       └── index.html               ← "PDCA Toolkit"
├── README.md
└── .gitignore
```

Each decision tree lives in its own folder so it can be linked or embedded
independently, and so it's easy to add more tools later.

## Live URLs

After GitHub Pages is enabled (see below), the trees are live at:

| Tree | URL |
|---|---|
| Landing | `https://<your-username>.github.io/CI-L1-toolkit/tools/dt-landing/` |
| Sponsor | `https://<your-username>.github.io/CI-L1-toolkit/tools/dt-sponsor/` |
| PDCA toolkit | `https://<your-username>.github.io/CI-L1-toolkit/tools/dt-toolkit/` |
| Index of all | `https://<your-username>.github.io/CI-L1-toolkit/` |

## One-time setup

### 1. Push to GitHub

Open the folder in VS Code, open the terminal (`` Ctrl+` ``), and run:

```powershell
git init
git add .
git commit -m "Initial commit: CI L1 toolkit"
git branch -M main
git remote add origin https://github.com/<your-username>/CI-L1-toolkit.git
git push -u origin main
```

Replace `<your-username>` with the username from your GitHub repo URL.

### 2. Enable GitHub Pages

1. Go to your repo on GitHub.
2. Click **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick **`main`** and folder **`/ (root)`**, then click **Save**.

Within a minute or two, GitHub will publish the site. The Pages settings page
will show your live URL at the top.

## Day-to-day workflow

1. Edit a file (e.g. `tools/dt-sponsor/index.html`).
2. In VS Code's Source Control panel (`Ctrl+Shift+G`), stage, commit, and push.
3. GitHub Pages redeploys automatically within ~60 seconds.
4. Hard-refresh the SharePoint page (Ctrl+F5) to see the update.

## Embed in SharePoint

For each tree, add a SharePoint **Embed** web part with its URL.

**Embed URL examples** (replace `YOUR-USERNAME`):

```
https://YOUR-USERNAME.github.io/CI-L1-toolkit/tools/dt-landing/
https://YOUR-USERNAME.github.io/CI-L1-toolkit/tools/dt-sponsor/
https://YOUR-USERNAME.github.io/CI-L1-toolkit/tools/dt-toolkit/
```

If the Embed web part rejects the URL, ask a SharePoint admin to add
`*.github.io` to allowed domains: **SharePoint admin centre → Settings →
Pages → HTML Field Security**.

### Manual iframe code (if needed)

If you'd rather paste raw iframe HTML (e.g. into a Markdown web part):

```html
<iframe
  src="https://YOUR-USERNAME.github.io/CI-L1-toolkit/tools/dt-landing/"
  width="100%"
  height="900"
  style="border:0;"
  title="Continuous Improvement at CoVE"
  loading="lazy">
</iframe>
```

Adjust `height` per tree if content is cut off or has too much empty space.

## Adding more tools later

1. Create `tools/<new-tool-name>/index.html`.
2. Add a link to it from the main `index.html`.
3. Commit and push - GitHub Pages redeploys automatically.

## Custom domain (optional)

Set up a nicer URL like `tools.yourcompany.com.au` under
**Settings → Pages → Custom domain**. Requires a CNAME at your DNS provider.
Update SharePoint Embed URLs afterwards.

## Notes

- GitHub Pages sites are **public** - anyone with the URL can view them.
  Check with your team before publishing anything that exposes internal-only
  information.
- HTTPS is enabled by default.
