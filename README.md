# Clinton Onuoha — Portfolio

Personal portfolio of Clinton Onuoha, front-end & geospatial engineer in Berlin.

**Live:** https://clintononuoha.com

## About

A single-page site that brings together two tracks: front-end and mobile engineering (React Native, TypeScript) and surveying and geoinformatics (GIS, QGIS, Python, MATLAB, PostgreSQL). Currently studying for an M.Sc. in Geodesy & Geoinformation Science at TU Berlin.

Design details:
- Terminal-style navigation that types the section you're in
- Topographic contour background and a drifting triangulation network of survey control points
- Live latitude/longitude readout mapped around Berlin
- Animated site-plan traverse in the field-work section
- Light and dark themes

## Structure

```
index.html        # the whole site: HTML, CSS and JS in one file
Clinton_CV.pdf    # downloadable CV
```

No build step and no dependencies apart from Google Fonts.

## Run locally

```bash
python3 -m http.server 5173
```

Then open http://localhost:5173.

## Deploy

Hosted on Cloudflare Pages. To publish changes, upload this folder under **Workers & Pages → clinton-portfolio → Create deployment**, or connect this repo to Pages with no build command and `/` as the output directory.
