# JINO Tokyo Local Mirror

High-fidelity local mirror of the Utopia Tokyo experience, customized to JINO branding.

## What This Contains

- Static mirrored site assets and pages
- Branding updates:
  - Top-left wordmark: `JINO TOKYO`
  - Home hero title: `JINO TOKYO`
  - Footer lockup: `JINO TOKYO`
  - Preloader letter sequence updated to JINO
- Preserved visual behavior from captured runtime assets (animations/effects retained from source capture)

## Project Structure

- `www.utopiatokyo.com/` : mirrored HTML routes (`index.html`, `minigame.html`)
- `cdn.prod.website-files.com/` : mirrored Webflow CSS/media
- `cdn.navire.app/` : mirrored game and motion/runtime assets
- `unpkg.com/`, `cdn.jsdelivr.net/`, `d3e54v103j8qbb.cloudfront.net/` : mirrored dependency assets

## Local Run

Recommended local server (from recon workspace):

```bash
node /Users/sharan/Desktop/brainstorm/utopia-tokyo-clone-recon/scripts/serve_local_mirror.mjs
```

Then open:

- `http://127.0.0.1:4321/`
- `http://127.0.0.1:4321/minigame`

## Quality Notes

- Local-first serving is validated for `/` and `/minigame`
- No large binary objects over GitHub single-file threshold were included
- Repo is intentionally static and deployment-agnostic

## Credits

- Original website concept/experience assets are from the mirrored source site and its creators
- Local mirror pipeline, packaging, and delivery updates: **JD Digital Systems**

## Documentation

- [Deployment](docs/DEPLOYMENT.md)
- [Quality Checklist](docs/QUALITY_CHECKLIST.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
