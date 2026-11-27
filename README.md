# Design Factory Shenzhen

南方科技大学创新创意设计学院 Design Factory Shenzhen 双语展示网站。

## Public website

https://katoyue.github.io/DFSZ/

## Publish with GitHub Pages

In **Settings → Pages**, select **Deploy from a branch**, then **main** and **/ (root)**. Save. GitHub Pages publishes updates when changes are pushed to main.

## Local preview

Run `npm run preview`, then open http://localhost:4173/. No dependencies or build step are required. Run `npm run check` for JavaScript syntax validation.

## Content and pages

- `app.js`: layout, navigation and page copy.
- `content.js`: activity and collaboration records.
- `styles.css`: shared typography, layout and responsive styles.
- `assets/`: images and self-hosted fonts.
- `index.html`, `space.html`, `activities.html`, `collaboration.html`: public pages.

The site is entirely static. Feedback submission, online copy editing, authentication and database code are not included. Activity cards open the original external articles. Asset provenance is recorded in `assets/activity-cover-sources.json`; portrait and School imagery retain their original attribution and ownership.
