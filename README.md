# Photo Location

Static web app that shows where a photo was taken.

## Features
- Pick, drag-and-drop, or take a photo
- Reads EXIF GPS in the browser (photo is never uploaded)
- Reverse-geocodes to place, street address, city, county, state/region, postcode, country and coordinates
- Open in Maps link and Copy address
- Separate, clearly labelled approximate IP address / IP geography panel
- Use my current location
- Latitude/longitude lookup
- Local history saved only in the browser
- Installable PWA (manifest + service worker)

## Free services used (no API keys)
- Address lookup: OpenStreetMap Nominatim
- IP location: ipwho.is, with ipapi.co fallback
- Map link: Google Maps search URL

All lookups fail gracefully: coordinates and the map link still work if a lookup is unavailable.

## Deploy
Upload these files to a GitHub repository, then import the repository in Vercel as a static site.
No build command and no environment variables are needed. Output/root directory is the repository root.

Files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `README.md`
