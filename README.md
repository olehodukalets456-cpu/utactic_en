# UTACTIC — Dealers and Government Sales (Europe)

Static B2B landing page for UTACTIC partners in Europe, in English (`index.html`) and Ukrainian (`uk/index.html`). One page, two tabs:

- `index.html#dealers` — Become a UTACTIC dealer (opens by default)
- `index.html#gov` — Government and institutional sales

## Where form submissions go

Set `FORM_ENDPOINT` at the bottom of `index.html` to a webhook URL (Make.com, Zapier, Formspree or a CRM).
The form posts JSON with every field plus `form`, `page` and `sent_at`.
While `FORM_ENDPOINT` is empty, submitting opens the visitor's email app with the filled-in form addressed to info@utactic.com.

## Ukrainian version

`uk/index.html` is generated from `index.html`. After editing the English page, run:

    python3 tools/build_uk.py

The script stops and lists any English text it can't find, so a changed sentence needs its translation updated in `tools/build_uk.py`.

## Files

- `index.html` — English page, styles and script
- `uk/index.html` — Ukrainian page (generated)
- `tools/build_uk.py` — translations and the build script
- `assets/logo-white.svg`, `assets/favicon.svg` — UTACTIC logo
- `assets/img/` — product photos from utactic.com
