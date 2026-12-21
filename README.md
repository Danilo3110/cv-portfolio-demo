# Online CV & Portfolio Template

A one-page personal website for developers, designers and other job seekers, with all content in one file and a print layout that turns the same page into a one-page A4 CV in PDF. Designed and built by Webartee.

[![Live demo](https://img.shields.io/badge/Live_demo-cv--portfolio--demo.webartee.com-4338ca?logo=cloudflare&logoColor=white)](https://cv-portfolio-demo.webartee.com/)
[![React 19.3](https://img.shields.io/badge/React-19.3-149eca?logo=react&logoColor=white)](https://react.dev)
[![Vite 8.3](https://img.shields.io/badge/Vite-8.3-646cff?logo=vite&logoColor=white)](https://vite.dev)
[![Sass 1.108](https://img.shields.io/badge/Sass-1.108-cc6699?logo=sass&logoColor=white)](https://sass-lang.com)

[Live demo](https://cv-portfolio-demo.webartee.com/) · [PDF version](docs/sample-cv.pdf) · [Print preview](https://cv-portfolio-demo.webartee.com/?print) · [Webartee](https://webartee.com)

> [!NOTE]
> The person, companies and projects in this demo are fictional.

## Screenshots

![Website screenshot](docs/screenshot-desktop.png)

| Mobile | Printed CV (A4) |
|---|---|
| <img src="docs/screenshot-mobile.png" alt="Mobile screenshot" width="280"> | <img src="docs/screenshot-print.png" alt="Printed CV" width="420"> |

## Features

- Sections: intro with key stats, About, Experience (timeline with calculated durations), Skills, Education & certificates, Languages, Projects and Contact.
- **"Download CV" button** opens the print dialog. Print styles turn the page into a two-column A4 CV without navigation or buttons. The PDF contains real, selectable text, so applicant tracking systems can read it.
- **`?print` preview** shows exactly how the PDF will look, without opening the print dialog.
- **Light and dark theme** and four accent colors (the demo lets visitors try them; turn the picker off for a real site). The PDF is always light.
- **Contact form** with validation (demo mode on the live site, nothing is sent) and a copy-email button.
- **SEO:** title, description, Open Graph and schema.org `Person` data are written into `index.html` at build time from the same content file.
- Responsive, accessible (skip link, focus styles, ARIA labels, `prefers-reduced-motion`) and with no external images.

## Make it yours

1. Edit `src/content.js`: name, contact, experience (dates as `'2023-03'`, `end: null` for the current job), skills, projects and so on.
2. Choose `theme.accent` (`indigo`, `teal`, `rose` or `amber`) and set `showThemePicker: false`.
3. Optional photo: put it in `public/` and set `photo: '/photo.jpg'`. Without a photo the initials are shown.
4. Update `meta.siteUrl` and `public/favicon.svg`.
5. Open `/?print` and check that the CV fits on one page.

## Tech stack

React 19 · Vite · SCSS · lucide-react · Vitest

## Getting started

Requires Node.js 24 or newer (see `engines` in `package.json`).

```bash
npm install
npm run dev        # http://127.0.0.1:5184
npm test           # unit tests
npm run build      # production build in dist/
```

On Windows you can also double-click `start.cmd`.

## Notes

The person, companies and projects in this demo are fictional.

## License

No license has been specified. © 2026 Danilo Lukić, all rights reserved.

## Cloudflare deployment

Cloudflare Workers Builds watches `main` on GitHub and uses Node.js 24. The build command is `npm run build` and the deploy command is `npx wrangler deploy`. Check the commit and the deployment result in Workers & Pages after each push.

This public demo uses `X-Robots-Tag: noindex, follow` in `public/_headers`. Keep branch previews disabled and verify the custom hostname after deployment.

Run `npm ci`, then `npm run deploy` with an authenticated Wrangler session. The static build is served only at [cv-portfolio-demo.webartee.com](https://cv-portfolio-demo.webartee.com).
