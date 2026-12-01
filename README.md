# UTACTIC — Dealers and Government Sales (Europe)

Static B2B landing page for UTACTIC partners in Europe. One page, two tabs:

- `index.html#dealers` — Become a UTACTIC dealer (opens by default)
- `index.html#gov` — Government and institutional sales

## Where form submissions go

Set `FORM_ENDPOINT` at the bottom of `index.html` to a webhook URL (Make.com, Zapier, Formspree or a CRM).
The form posts JSON with every field plus `form`, `page` and `sent_at`.
While `FORM_ENDPOINT` is empty, submitting opens the visitor's email app with the filled-in form addressed to info@utactic.com.

## Files

- `index.html` — page, styles and script
- `assets/logo-white.svg`, `assets/favicon.svg` — UTACTIC logo
- `assets/img/` — product photos from utactic.com
