# Mohan Krishna Otikunta — Portfolio

Personal portfolio site: software engineer, applied AI. It's a single static `index.html` with no build step and no dependencies to install.

## Run locally

Open `index.html` in a browser.

## Deploy with GitHub Pages

1. Create a repository named `<your-username>.github.io`. You can use any other name, but then the site lives at `<your-username>.github.io/<repo-name>`.
2. Add `index.html` (and this README) to the root of the repo and push to `main`.
3. In the repo, go to **Settings → Pages → Build and deployment**, set the **Source** to "Deploy from a branch", and pick `main` / `/ (root)`.
4. The site goes live at `https://<your-username>.github.io` within a minute or two.

## Editing

- **Content** is plain HTML, written section by section.
- **Skills, games, the hero demo and the rotating tagline** are short arrays near the bottom of the file, in the `<script>` block (`sk`, `games`, `nodes`, `phr`).
- **Colors** are CSS variables at the top of the file (`--blue`, `--hot`, `--sun` and so on), with dark-mode versions built in.
