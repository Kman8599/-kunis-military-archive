# Kunis Family Military Archive

This folder is an installable Progressive Web App (PWA) designed for iPhone.

## What is included
- Searchable ancestor database
- Family-line filter
- Conflict / era filter
- Interactive military timeline
- Individual ancestor profile dialogs
- Evidence-status labels
- Offline caching after the first successful visit
- iPhone Home Screen icons

## Install on iPhone
A PWA must be served from an HTTPS website. Opening `index.html` as a local file is fine for a basic preview, but iPhone installation/offline caching requires hosting.

### Easiest hosting options
1. GitHub Pages
   - Create a new repository.
   - Upload the contents of this folder to the repository root.
   - In repository Settings → Pages, deploy from the main branch.
   - Open the resulting HTTPS site in Safari on the iPhone.
2. Netlify / Cloudflare Pages
   - Create a static site and upload this folder.
   - Open the HTTPS URL in Safari.

### Add to Home Screen
In Safari:
1. Tap Share.
2. Tap Add to Home Screen.
3. Keep the name `Military Archive` or rename it.
4. Tap Add.

## Editing the genealogy data
The ancestor database is near the top of `app.js` in the `ANCESTORS` array.

Each record can contain:
- name
- dates
- line
- relationship
- conflicts
- rank
- unit
- notes
- status

Evidence status values currently supported:
- documented
- reconstruction
- tradition
- context

## Research integrity
Missing data has intentionally been left blank or marked as not yet entered. The app does not invent source citations, units, dates, relationships, or military details.

Version 1 — August 2026
