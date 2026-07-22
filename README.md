# Expense Claim Builder

Upload receipt photos or PDFs and auto-fill a staff cash reimbursement claim form. Runs entirely in your browser — no server, no install, no account required.

**Use it:** open `index.html` in a browser, or use the GitHub Pages link for this repo (see the repo's "About" section on GitHub, or Settings → Pages once enabled).

## How it works

- Drop in receipt photos or PDFs — each one is read automatically.
- By default, receipts are read with free on-device OCR ([Tesseract.js](https://github.com/naptha/tesseract.js)) — nothing to pay for, nothing sent anywhere.
- Optionally, paste your own [Anthropic API key](https://console.anthropic.com/settings/keys) to use Claude's AI vision instead, for sharper reading of messy or handwritten receipts. The key is only kept in memory for that browser tab and is never saved or sent anywhere except directly to Anthropic's API.
- Fill in your own name and bank details in the form — nothing is pre-filled, and nothing you type is saved or uploaded anywhere.
- "Print / Save as PDF" lays the claim out to match the Staff Cash Reimbursement Form and opens your browser's print dialog.
- "Download collated receipts" bundles all uploaded receipt images into a single PDF for your records.

## Privacy note

This is a static HTML file with no backend. Nothing you enter is transmitted anywhere unless you supply your own Anthropic API key, in which case receipt images are sent directly from your browser to Anthropic's API using that key.
