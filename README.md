# Alyssa R. Mrdjenovich — Resume Website

A modern, single-page resume website for **Alyssa R. Mrdjenovich**, IT Internal Audit & Risk Consulting Leader.

## Features

- **Clean, contemporary design** with a warm beige & sage green color scheme
- **Fully responsive** — looks great on desktop, tablet, and mobile
- **Single HTML file** — no build tools or dependencies required
- **Google Fonts** — Inter (body) and Playfair Display (headings)
- **CSS-only animations** with a lightweight Intersection Observer for scroll fade-ins
- **Smooth scroll navigation** with a sticky, frosted-glass navbar
- **Timeline-style experience section** with role cards
- **Accessible** — semantic HTML, proper heading hierarchy, alt text, ARIA labels

## Sections

1. **Hero** — Name, title, and contact information
2. **About** — Professional summary with highlight stats
3. **Experience** — Timeline layout with four employers
4. **Skills & Expertise** — Interactive tag grid
5. **Education** — Card with honors badge
6. **Certifications** — Badge-style credential cards
7. **Affiliations & Community** — Organization listing
8. **Footer** — Contact links and copyright

## Deploy to GitHub Pages

1. **Create a new GitHub repository** (e.g., `alyssa-resume`):
   ```bash
   gh repo create alyssa-resume --public --clone
   cd alyssa-resume
   ```

2. **Copy the site files** into the repo:
   ```bash
   cp /tmp/alyssa-site/index.html .
   cp /tmp/alyssa-site/README.md .
   ```

3. **Commit and push:**
   ```bash
   git add .
   git commit -m "Initial resume site"
   git push origin main
   ```

4. **Enable GitHub Pages:**
   - Go to **Settings → Pages** in the repository
   - Under **Source**, select **Deploy from a branch**
   - Choose **main** branch and **/ (root)** folder
   - Click **Save**

5. Your site will be live at `https://<username>.github.io/alyssa-resume/` within a minute or two.

### Custom Domain (Optional)

To use a custom domain like `alyssamrdjenovich.com`:

1. Add a `CNAME` file to the repo root containing your domain name
2. Configure your DNS provider with a CNAME record pointing to `<username>.github.io`
3. Enable HTTPS in the Pages settings

## Local Preview

Simply open `index.html` in any modern browser:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Markup | HTML5 (semantic) |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Fonts | Google Fonts (Inter, Playfair Display) |
| Animations | CSS transitions + Intersection Observer API |
| Icons | Inline SVG (Material Design inspired) |
| Build Tools | None required |

## License

© 2025 Alyssa R. Mrdjenovich. All rights reserved.
