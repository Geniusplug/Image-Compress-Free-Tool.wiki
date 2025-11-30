# Image-Compress-Free-Tool — Wiki

Welcome to the Image-Compress-Free-Tool wiki. This project is a client-side image compressor with a one-time contact-info modal. Use this wiki to find quick setup steps, how to collect one-time user info (Google Form or Apps Script), troubleshooting, and deployment notes.

---

## Quick links
- Code: https://github.com/Geniusplug/Image-Compress-Free-Tool


---

## Overview
This repo contains a single-page client app that:
- Lets users drop/select images and compress them (JPEG/WebP/PNG) entirely in the browser.
- Shows a one-time "Quick Info" modal to collect Name, Email, WhatsApp, Address.
- Submits the modal data either:
  - Option A (recommended): to a Google Form via a hidden iframe (no server, no CORS).
  - Option B: to a Google Apps Script web app (server endpoint) which writes to a spreadsheet (requires deployment and secret).

The app stores a small localStorage flag so the modal won't reappear after submit/skip.

---

## What’s in the repo
- index.html — The HTML shell and modal markup. Includes SEO meta tags.
- style.css — Page styles (if present).
- app.js — Full client logic:
  - Image handling and compression
  - Modal show/skip/submit
  - Google Form hidden-iframe submission + success toast
  - (Alternate Apps Script POST flow is present in earlier commits if you prefer server-side.)
- (Optional) Code.gs — Example Apps Script endpoint (if you want to use Apps Script instead of Google Forms).

---

## Option A — Use Google Form (no server, easiest)
We recommend Google Form + hidden iframe because:
- No server deploy required.
- Submissions go to the form's linked Google Sheet automatically.
- Avoids CORS and "Failed to fetch" issues that appear with fetch POSTs to Apps Script.

How to configure:
1. Create a Google Form with fields: Name, Email, WhatsApp Number, Address.
2. Click Responses → Create spreadsheet (link to a Sheet).
3. Click the three dots → Get prefilled link → type temporary values into all fields → Get link → Copy the generated URL.
4. From the prefilled URL you will get query params such as:
   - entry.1234567890=...
   - entry.0987654321=...
5. In app.js set:
   - FORM_ID to the ID in the form URL (the long string after `/d/e/`).
   - ENTRY_NAME / ENTRY_EMAIL / ENTRY_WHATSAPP / ENTRY_ADDRESS to the corresponding `entry.xxx` names found in the prefilled URL.
6. Commit and deploy the static site (or open index.html locally). Test in an incognito window:
   - Modal should appear
   - On Submit, modal closes and a success toast appears
   - A response should appear in the Form → Responses or linked Sheet

Quick method to get entry IDs (prefill):
- From the form editor: three dots → Get prefilled link → fill values → Get link
- That link will contain `entry.XXXX` keys — copy those into app.js.

Alternatively get IDs via Console on the form VIEW page:
- Open the form view (not the editor) and run a small JS snippet in Console to list `[name^="entry."]` fields (the wiki codebase contains a snippet used earlier).

---

## Option B — Use Google Apps Script (if you need server-side)
If you prefer to send to Apps Script (for validation, custom logic, or different storage), use the Code.gs provided in the repo. Key points:
- doPost(e) and doGet(e) must be top-level functions (not wrapped inside another function).
- SECRET_TOKEN in Code.gs must exactly match CLIENT_SECRET in app.js.
- After editing Code.gs:
  - Save, Deploy → New deployment → Web app
  - Execute as: Me
  - Who has access: Anyone, even anonymous
- Use the exec URL (the “web app” URL) in app.js as WEBAPP_URL.



## Deploy / Publish
- Option 1 (Static host): host HTML/CSS/JS on GitHub Pages or any static host.
- Option 2 (S3/Netlify/Vercel): upload the static site.
- If using Apps Script for storage
