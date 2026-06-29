# Akshay Kumar S — Portfolio v2 (Editorial style)

A bold, editorial-style one-page portfolio — inspired by the layout structure of a
Framer "creative portfolio" template, rebuilt in React with Akshay's real details.

## Run it locally

Requires [Node.js](https://nodejs.org) (v18+).

```bash
cd sawad-portfolio
npm install
npm run dev
```

Open the printed URL (usually **http://localhost:5173**).

## Build for deployment

```bash
npm run build
```

Outputs static files to `dist/` — deploy that folder to Vercel, Netlify, or GitHub Pages.

## Customizing

- All content (projects, journey, tools, stats) lives in arrays near the top of
  `src/Portfolio.jsx` — easy to find and edit.
- The hero currently shows your initials "AK" in a colored blob instead of a photo.
  To use a real photo, replace the `<span className="portrait-initials">AK</span>`
  block with an `<img src="/your-photo.jpg" alt="Akshay Kumar S" />` (and drop the
  image file into the `public/` folder).
- The nav's "Resume" button links to `/resume.pdf` — add a `resume.pdf` file to the
  `public/` folder for that link to work.
