# AI Greeting Cards — website

Static informational site for the AI Greeting Cards WhatsApp service.
Published with GitHub Pages through GitHub Actions.

## Structure

- `public/` — the published site (`index.html`, `styles.css`, `favicon.svg`)
- `.github/workflows/pages.yml` — build and deploy workflow

## Before going live

Replace every visible placeholder in `public/index.html`:

- `[LEGAL_ENTITY_NAME]`
- `[CONTACT_EMAIL]`
- `[BUSINESS_PHONE]`
- `[BUSINESS_ADDRESS]`
- `[PRIVACY_CONTACT_EMAIL]`
- `[EFFECTIVE_DATE]`
- `[RETENTION_PERIOD]`
- `[GOVERNING_LAW]`

Search for `[` in `public/index.html` to find them all. Do not invent legal
or contact details.

## Deploy

The workflow runs on every push to `main` that changes `public/**` or the
workflow itself. In the repository settings, set **Pages → Build and
deployment → Source** to **GitHub Actions**.

No secrets, environment variables, or build step are required.
