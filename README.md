# Client Finder

A responsive, static lead-management dashboard for prospect research in Indore, Madhya Pradesh.

## Live prospect discovery

The Business Finder can query public OpenStreetMap data through Nominatim (to locate Indore) and Overpass API (to retrieve mapped businesses). It supports broad business categories and keyword filtering, displays mapped website/phone/address details when contributors have added them, links back to the source map object, and lets you import a listing into your lead pipeline.

Important data limitations:
- OpenStreetMap is community-maintained and is not a complete business directory.
- A missing website field means only that no website is listed in that map record. It does **not** prove the business has no website.
- A listed website is not automatically classified as outdated; review it manually.
- Contact details may be absent or stale. Verify every prospect before outreach.
- Use the data responsibly and follow applicable privacy, marketing and contact rules.

Data attribution: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright. Discovery uses the public Nominatim and Overpass services and is subject to their availability and usage policies.

## Storage and deployment

This version stores leads and commission settings in the current browser's `localStorage`. It has no login or cloud database, so records do not automatically sync across browsers/devices. The discovery search is live, but imported leads are saved locally.

To deploy on Vercel, keep `index.html` at the repository root and use the `Other` framework preset with no build command or output directory. Commit updates to the repository to trigger a new deployment.
