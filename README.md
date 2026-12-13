# TV Remote website

The public website for **TV Remote**, a phone remote for Samsung smart TVs: https://begentapps.github.io/tvremote/

It's a [docsify](https://docsify.js.org/) site: everything served is in `docs/`. Every push to `main` publishes it to
GitHub Pages (`.github/workflows/deploy-website.yaml`).

- Privacy policy (the URL for the store listings): https://begentapps.github.io/tvremote/#/PRIVACY
- Help and support: https://begentapps.github.io/tvremote/#/help

Preview locally: `python -m http.server -d docs 3000`, then open http://localhost:3000.
