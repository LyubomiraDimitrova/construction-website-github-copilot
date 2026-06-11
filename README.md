[README.md](https://github.com/user-attachments/files/28833927/README.md)
# Construction Company Website

This workspace contains three static construction website variants. Each folder is ready to deploy to Netlify using the included `netlify.toml` file.

## Site folders

- `Cline`
- `Codex Construction Website`
- `GitHub Copilot`

## Deployment instructions

### Option 1: Deploy through Netlify web UI

1. Go to https://app.netlify.com/
2. Create a new site from Git or drag and drop a folder.
3. If using Git, connect your repository and choose the folder you want to deploy.
4. Set the publish directory to the selected folder (for example, `Cline`).
5. Netlify will use the folder's `netlify.toml` file to publish the site.

### Option 2: Deploy using Netlify CLI

1. Install Netlify CLI if needed:
   ```bash
   npm install -g netlify-cli
   ```
2. Log in to Netlify:
   ```bash
   netlify login
   ```
3. Deploy a selected site folder:
   ```bash
   netlify deploy --dir="Cline" --prod
   ```
   Replace `Cline` with `Codex Construction Website` or `GitHub Copilot` as desired.

## Notes

- Each folder is a static HTML/CSS site and has its own `netlify.toml` configuration.
- No build step is required because the site publish directory is the folder itself.
