# BRAVE SITES
A fully static website showcase by Brave Studios. No dependencies, build tools, backend, external fonts or paid services.

## Review before publishing
Open the separate BRAVE-SITES-preview.html file in Chrome or Edge, or serve this folder locally:
```bash
python -m http.server 8080
```
Visit http://localhost:8080 in your own browser. Screenshots are included locally; embedded live sites and WhatsApp require internet.

## GitHub Pages
This repository is already hosted on GitHub. To publish updates, keep `.nojekyll` and the assets directory in `main`, then confirm Settings > Pages is configured to deploy from `main` / (root). Check the Pages deployment status before testing the site URL: https://pratikrajputbrave.github.io/brave-sites/

## Add or update a project
Edit projects.json. Every item uses a unique id, name, category, repo, HTTPS url, local screenshot path, description, features array, tech and accent. Put the screenshot JPEG in assets/previews and add its path to the record. No JavaScript edits required for the hosted site. Existing projects are read from projects.json on HTTP(S). The data embedded in index.html is a snapshot for offline fallback; if editing for offline use too, replace the project-data script contents with the updated JSON. The featured hero is fixed to Khan's Kitchen and may be changed separately in index.html.

## Notes
- Nine public live websites checked on 2026-12-21; screenshots captured from the actual pages.
- This catalogue includes public work, not private repos. Some existing websites have placeholder content; screenshots reflect their current state.
- The screenshot view is a desktop capture, not a simulated mobile screenshot. Select Desktop, Tablet, or Mobile for the live responsive iframe (1280, 768, 390 CSS px respectively).
- Some websites may block embedding or fail to load; browsers cannot reliably detect cross-origin frame failures, so choose Screenshot or Open website.
- Quotation form opens WhatsApp with a pre-filled message to +91 91365 43329. Nothing is automatically sent. Budget bands are customer preferences, not published prices.
- To avoid stale offline content, compare the inline `project-data` JSON with `projects.json` after editing the catalogue. Check that all screenshot files exist and all project IDs are unique before merging.
