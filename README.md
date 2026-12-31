# QR Code Generator — React

![QR Code Generator overview](./overview.gif)

A clean, single-screen React app that turns any text or URL into a QR code you can download as an image. Pick a background color and output size, generate the code, and preview it instantly — no backend or API key required.

**Live Demo:** [https://muniralways.github.io/React-QR-code-generator-app-/](https://muniralways.github.io/React-QR-code-generator-app-/)

## Overview

QR Code Generator is a small frontend project built to practise React state management and API-driven UI updates. The QR image is rendered by the free [QR Server API](https://goqr.me/api/) (no key required), while React handles the form, options and preview.

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19, JSX |
| Styling | CSS3 |
| QR generation | QR Server API (`api.qrserver.com`) |
| Tooling | Create React App (`react-scripts` 5), npm |
| Hosting | GitHub Pages |

## Features

- Generate a QR code from any text or URL
- QR preview refreshes when the background color or dimension changes
- Background color picker
- Dimension slider from **200 px to 600 px**
- Download button for the generated QR image
- Clean, focused single-screen layout with no backend

## Dependencies

**npm packages** (from `package.json`):

- `react`, `react-dom` — UI library
- `react-scripts` — dev server and production build (Create React App)
- `web-vitals`, `@testing-library/*` — CRA defaults for performance and tests

**External service:**

- [QR Server API](https://goqr.me/api/) — generates the QR image; no API key needed.

## Run Locally

**Prerequisites:** Node.js 18+ and npm.

```bash
git clone https://github.com/muniralways/React-QR-code-generator-app-.git
cd React-QR-code-generator-app-
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

If your npm version reports peer-dependency conflicts with `react-scripts` 5, run `npm install --legacy-peer-deps`.

**Production build:**

```bash
npm run build
```

The optimized build is written to `build/`. The `homepage` field in `package.json` is set to the GitHub Pages URL, so the build works correctly when hosted at `/React-QR-code-generator-app-/`.

## Project Structure

```
├── public/              # Static assets and HTML template
├── src/
│   ├── QrCode.jsx       # Input, options, preview and download logic
│   ├── App.js           # Renders <QrCode />
│   ├── index.js         # React entry point
│   ├── App.css          # Page styling
│   └── index.css
├── overview.gif         # Demo preview
└── package.json
```

## Challenges & How I Solved Them

- **Only generating a QR code when the user asks:** the text field is stored in a temporary state (`temp`) and committed to `word` on button click, so the QR code does not regenerate on every keystroke.
- **Refreshing the preview when options change:** a `useEffect` with `[word, size, bgColor]` dependencies rebuilds the QR URL whenever the generated value, background color or size changes.
- **Special characters in input:** the text is passed through `encodeURIComponent` before building the QR Server URL, so spaces, `&`, `?` and non-Latin text work correctly.
- **Background color formatting:** the native color input returns a `#rrggbb` value, while the API expects hex without `#` — the leading character is stripped with `substring(1)`.
- **Download with no backend:** the Download button links to the generated image URL with a `download` filename hint. Because the image is served from another origin, the browser may open it instead of saving it directly.
- **Deploying to a project sub-path:** the `homepage` field in `package.json` was set before building so the static assets resolve correctly on GitHub Pages.

## Why These Technologies?

- **React:** keeps the input, options and generated QR image in sync with simple state; `useState` + `useEffect` cover the whole feature set.
- **QR Server API:** removes the need to bundle a QR-encoding library or write an encoder, keeping the JavaScript bundle small (about 60 KB gzipped).
- **Create React App:** zero-config dev server and production build, so the focus stays on the UI.
- **GitHub Pages:** free static hosting for a frontend-only project.

## Links

- **Live Demo:** https://muniralways.github.io/React-QR-code-generator-app-/
- **Repository:** https://github.com/muniralways/React-QR-code-generator-app-
- **QR Server API:** https://goqr.me/api/

## About the Author

**Shirajam Munir** — Full-Stack MERN Developer

- Portfolio: https://shirajam-munir.vercel.app/
- LinkedIn: https://www.linkedin.com/in/munirbd/
- GitHub: https://github.com/muniralways
- Email: mdmunir2026@gmail.com
