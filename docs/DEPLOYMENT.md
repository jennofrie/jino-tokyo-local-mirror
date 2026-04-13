# Deployment

## Supported Deployment Types

- Static file hosting (Netlify, Vercel static output, Cloudflare Pages, S3 + CDN)
- Node static serving

## Local Development

Run:

```bash
node /Users/sharan/Desktop/brainstorm/utopia-tokyo-clone-recon/scripts/serve_local_mirror.mjs
```

## Static Host Deployment

1. Upload repository root as static site content.
2. Ensure routes resolve as:
   - `/` -> `www.utopiatokyo.com/index.html`
   - `/minigame` -> `www.utopiatokyo.com/minigame.html`
3. Keep asset folders at repository root to preserve relative links.

## Production Checks

- Home page loads without console errors.
- Minigame route loads and assets resolve.
- Branding renders as `JINO TOKYO` in nav, hero, and footer.
