# Vivan Bhardwaj — Developer Portfolio

A responsive personal portfolio website created for the Web Development Lab. It uses semantic HTML, modern CSS (Flexbox and Grid), responsive media queries, transitions, animations and a small JavaScript file for navigation and interactive effects.

## Sections
- Header and navigation
- Hero with animated role text and profile initials graphic
- About
- Skills
- Projects
- Contact
- Footer

## Files
- `index.html` — page structure and content
- `style.css` — theme, layout, responsive rules and animations
- `script.js` — mobile menu, rotating role text, reveal-on-scroll and current year

## View locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For a local development server, open the folder in VS Code and use the Live Server extension, or run `python -m http.server 8000` and visit `http://localhost:8000`.

## Responsive testing
Tested layout breakpoints are designed around:
- Desktop: wider than 900px
- Tablet: 681px–900px
- Mobile: 680px and below

Also test at 375px, 768px, 1024px and 1440px viewport widths. On mobile, the hero text appears above the profile card, navigation becomes a menu, and skill/project cards stack into one column.

## Before submission
1. Replace `your.email@example.com` in `index.html` with your real email.
2. Replace the GitHub and LinkedIn links with your profile URLs.
3. Review the name, university details and project descriptions.
4. Push the files to your public GitHub repository.

## Deploy with GitHub Pages
1. Create a public repository named `developer-portfolio`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. After deployment, your website will be available at `https://YOUR-USERNAME.github.io/developer-portfolio/`.

## Git commands
```bash
git init
git add .
git commit -m "feat: build responsive developer portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/developer-portfolio.git
git push -u origin main
```

## Technologies
HTML5 · CSS3 · JavaScript · Flexbox · CSS Grid · Media Queries · GitHub Pages
