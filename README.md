# Continuous Improvement Toolkit (Level 1)

Static toolkit hosted on **GitHub Pages**, embedded into SharePoint via the
**Embed** web part.

## Folder structure

```
CI-L1-toolkit/
├── index.html                       ← Toolkit landing page
├── tools/
│   └── decision-tree/
│       └── index.html               ← Decision tree
├── README.md
└── .gitignore
```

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

Replace `<your-username>` with your GitHub username (you can copy the full URL
from your repo's GitHub page).

### 2. Enable GitHub Pages

1. Go to your repo on GitHub: `https://github.com/<your-username>/CI-L1-toolkit`
2. Click **Settings** (top of the repo page).
3. In the left sidebar, click **Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, pick **`main`** and folder **`/ (root)`**.
6. Click **Save**.

Within a minute or two, GitHub will build and publish the site. The Pages
settings page will show the live URL at the top — it looks like:

```
https://<your-username>.github.io/CI-L1-toolkit/
```

Your decision tree will be at:

```
https://<your-username>.github.io/CI-L1-toolkit/tools/decision-tree/
```

Open it in a browser to confirm before embedding.

## Day-to-day workflow

Every time you push to `main`, GitHub Pages rebuilds automatically — usually
within 30-60 seconds.

To make changes:

1. Edit files locally.
2. In VS Code, open the Source Control panel (`Ctrl+Shift+G`).
3. Stage your changes (click the `+` next to each file, or stage all).
4. Write a commit message and click the **Commit** button.
5. Click **Sync Changes** (or **Push**) to send to GitHub.
6. Refresh your SharePoint page to see the update (you may need Ctrl+F5).

## Embed in SharePoint

1. Open the SharePoint page where you want the decision tree.
2. Click **Edit** (top-right).
3. Click the **+** to add a new web part.
4. Search for and pick **Embed**.
5. Paste the URL:
   `https://<your-username>.github.io/CI-L1-toolkit/tools/decision-tree/`
6. Click **Republish**.

### If the embed shows blank

Some tenants restrict which external domains the Embed web part can load. A
SharePoint admin can allow GitHub Pages via:

**SharePoint admin centre → Settings → Pages → HTML Field Security** —
add `*.github.io` to the allowed domains.

## Adding more tools later

Create a new folder under `tools/`, add an `index.html`, then link to it from
the main `index.html`:

```
tools/
├── decision-tree/
│   └── index.html
├── 5-whys/
│   └── index.html
└── pdca-tracker/
    └── index.html
```

Commit and push — GitHub Pages will redeploy automatically.

## Custom domain (optional)

If you want a nicer URL like `tools.yourcompany.com.au` instead of the default
`github.io` URL, GitHub Pages supports custom domains under
**Settings → Pages → Custom domain**. You'll need to add a CNAME record at
your DNS provider. Update the SharePoint Embed web part URL afterwards.

## Notes

- GitHub Pages sites are **public** — anyone with the URL can view them.
  This is fine for general-purpose CI tools but check with your team before
  publishing anything that exposes internal-only information.
- HTTPS is enabled by default. You don't need to configure SSL.
