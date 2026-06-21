# Emmanuella Amoako Obeng — Law Portfolio

A professional portfolio website for Emmanuella Amoako Obeng, LL.B. Candidate at UPSA Law School.

## Project Structure

```
├── index.html       # Main HTML file
├── styles.css       # All styles + animations
├── script.js        # Animations & interactivity
├── vercel.json      # Vercel deployment config
└── README.md
```

## Features
- Animated hero with floating particles and grid overlay
- Smooth scroll-reveal animations on all sections
- Animated stat counters
- Interactive skill and activity cards
- Responsive design (mobile-first)
- Gold cursor trail effect on desktop
- Active nav link highlighting on scroll

## Deploy to Vercel

### Option 1 — Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option 2 — Vercel Dashboard (recommended)
1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) and sign in
3. Click **Add New → Project**
4. Import the GitHub repository
5. Vercel will auto-detect the static site — click **Deploy**

## Customization

- **Add a photo:** Replace the `.image-placeholder` div in `index.html` with an `<img>` tag pointing to your photo file
- **Update LinkedIn URL:** Search for `linkedin.com/in/emmanuella-obeng` in `index.html` and replace with the correct profile URL
- **Add publications:** Add a new section following the same pattern as other sections
- **Colors:** All colors are CSS custom properties in `styles.css` under `:root`
