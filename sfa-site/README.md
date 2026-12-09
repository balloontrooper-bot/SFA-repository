# Seven Forms Academy site

Daily-synced SWGOH roster, recruitment and history page. Hosted free on GitHub Pages.

## Setup
1. Edit `config.json`: add one ally code per guild (any member works) and fill in the recruitment text.
2. Push to GitHub. Repo Settings > Pages > Source: **GitHub Actions**.
3. Actions tab > "Sync and deploy" > Run workflow. After that it runs daily on its own.

## Test locally
    docker run -d --name comlink -p 3000:3000 ghcr.io/swgoh-utils/swgoh-comlink:latest
    python scripts/sync.py
    cd site && python -m http.server 8000

## Notes
- The first run records the starting roster; joins, leaves, promotions and transfers are logged from the second run on.
- Player IDs are hashed in the public JSON; ally codes never appear on the site.
- History lives in `site/data/events.json` and `gp_history.json`. Keep them in the repo.
