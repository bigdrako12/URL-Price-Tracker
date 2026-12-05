# Price tracker

Checks your products once a day on GitHub Actions, keeps the price history in this repo, and publishes a dashboard at `https://YOUR-USERNAME.github.io/THIS-REPO/`.

## Files
- `pricewatch.py` – the tracker (browser automation, popup/age-gate handling, alerts)
- `products.json` – your list (edit it on GitHub, or use the Run workflow form)
- `site/index.html` – the dashboard
- `.github/workflows/check.yml` – the daily schedule and the add/remove form
- `data/history.json` – created automatically; one price reading per product per day

## Setup
1. Create a **public** repository (free GitHub Pages needs public; your product list and prices will be visible).
2. Upload `pricewatch.py`, `products.json`, `README.md` and the `site` folder (Add file > Upload files).
3. Add file > Create new file, name it `.github/workflows/check.yml` (typing the slashes makes the folders) and paste in the contents of check.yml.
4. Settings > Pages > Source: **GitHub Actions**.
5. Notifications: install the ntfy app, subscribe to a hard-to-guess topic, then Settings > Secrets and variables > Actions > New repository secret: `NTFY_TOPIC` = that topic. (Optional secrets: `WEBHOOK_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_TO`, `ANTHROPIC_API_KEY`.)
6. Actions tab > Check prices > Run workflow. Fill in a product URL and target price. The first run takes a few minutes.

## Day to day
- Add or remove products: Actions > Check prices > Run workflow (the form has fields for both).
- Checks run daily at 13:00 UTC; change the cron line in check.yml to move it.
- GitHub pauses scheduled workflows in public repos after 60 days without repo activity. If that happens, open Actions and click Enable workflow.
