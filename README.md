# ESLAM MANSOUR — React Frontend Portfolio

Portfolio built with **React + Vite**, using the personal photo, seven project links, UX research section, animated visual concepts, responsive layouts, theme toggle and five selectable accent colors.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173).

## Build for production

```bash
npm run build
npm run preview
```

The generated `dist/` folder can be deployed as static files.

## Deploy through GitHub + Vercel

1. Push the project source to a GitHub repository (exclude `node_modules` and `dist`).
2. Import it into Vercel.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. Each subsequent push can trigger another deploy.

## Feedback feature

The 1–5-star feedback form prepares an email addressed to `egamal652@gmail.com`, with rating and comments in the subject/body. **It does not store or publish ratings, and email delivery depends on the visitor having an email app configured.** The “Copy message” fallback lets them paste feedback into an email manually. To receive feedback without email-client interaction, integrate a backend or form service with permission and spam protection.

## Other notes

- Theme choice and accent color are saved locally in the visitor's browser.
- Animations are conceptual motion presentations, not captures of live project UI.
- `public/assets/profile.jpg` is the supplied personal portrait.
- Animations use lazy-loading to reduce initial network usage. This React conversion is for component-based maintenance; React itself does **not** guarantee a faster site. Optimize image assets and test performance for real-world gains.
- Edit projects and URLs inside `src/main.jsx`.
