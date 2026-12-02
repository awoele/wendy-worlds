# Wendy Worlds (Static Mirror)

Full self-contained static replica of `https://wendy-worlds.pages.dev/`, including all 3D WebGL valley textures, lazy-loaded React chunks, covers, PDFs, and localized video/image assets.

## Local Preview

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deployment Notes

- Compatible with both root-domain hosting (Cloudflare Pages, Vercel, Netlify) and subpath hosting (GitHub Pages `/<repo>/`).
- Includes `.github/workflows/deploy.yml` for GitHub Pages and `_redirects` / `404.html` for SPA routing.
- Note: GitHub Pages on **private** repositories requires a GitHub Pro / Team / Enterprise plan. On GitHub Free, private repositories can be deployed privately or publicly for free by importing this private GitHub repository into **Cloudflare Pages** or **Vercel** (output directory: `.`, build command: none).
