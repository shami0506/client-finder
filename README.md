# Client Finder

A responsive browser-based starter dashboard for managing prospect leads.

## Run locally
Open `index.html` in a modern browser. No installation is required.

## Deploy to a public URL (Vercel)
1. Create a GitHub account and a new repository named `client-finder`.
2. Upload `index.html` to the repository root.
3. Sign in to Vercel with GitHub at https://vercel.com/.
4. Choose **Add New → Project**, import `client-finder`, and deploy.
5. Vercel will provide a public `*.vercel.app` URL. You can change the project name in Vercel settings if the preferred subdomain is available.

## Current limitations
- This is the first frontend MVP. Leads and commission settings are saved in the current browser using localStorage. They do not sync across devices or users.
- No live business discovery or automated website auditing is connected yet. Do not treat demo/example data as real leads.
- For secure cross-device storage, login and live lead discovery, connect a hosted database (e.g. Supabase) and a verified business-data provider in the next phase.
- Commission percentage is a configurable placeholder; agree terms with your developer in writing.
