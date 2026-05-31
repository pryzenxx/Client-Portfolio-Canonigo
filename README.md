# Client-Portfolio-Canonigo

Portfolio website for Canonigo — graphic design, video editing, and digital marketing work.

## Contents

- `index.html` — main portfolio page
- `design/` — graphic design samples
- `video/` — video editing samples (stored with Git LFS)
- `Certificates/` — course certificates
- `resume/` — resume PDF
- `images/` — site assets

## Setup

Large video files use [Git LFS](https://git-lfs.github.com/). After cloning:

```bash
git lfs install
git clone https://github.com/pryzenxx/Client-Portfolio-Canonigo.git
```

## Live site

Open `index.html` in a browser, or deploy via [Vercel](https://vercel.com) / GitHub Pages.

### Vercel notes

- **Certificates** — the folder is `Certificates` (capital C). URLs must match exactly on Linux hosts.
- **Videos** — MP4s are stored with Git LFS (~2.5GB). They are excluded from the Vercel upload (see `.vercelignore`) and streamed from GitHub on the live site. For local preview, open the site from this folder so relative `video/` paths work.
- Optional: enable **Git LFS** under Project → Settings → Git if you want MP4s bundled on Vercel instead (may hit deployment size limits on the Hobby plan).
