# Jatin Singh — Personal Portfolio

A modern, high-end personal portfolio website featuring smooth animations, custom cursor, particle backgrounds, parallax effects, dark/light theme toggle, and a fully responsive layout.

## Run Locally

The simplest way:
1. Open `index.html` directly in your browser (Chrome, Firefox, Safari, Edge).

For best results (especially custom fonts), serve over a tiny local server:

```bash
# Python (built in on macOS / Linux)
python3 -m http.server 8000
# then open http://localhost:8000

# OR Node
npx serve .
```

## File Structure

```
portfolio/
├── index.html      # Page structure & content
├── styles.css      # All styling (dark/light themes, animations)
├── script.js       # Interactivity (cursor, particles, animations)
└── README.md       # This file
```

## What to Customize

Search for the keyword `PLACEHOLDER` inside `index.html` — every spot where I needed real info from you is marked there. Below is the full list:

### 1. Hero (`#home`)
- `[Your Title / Role]` — e.g. "Software Engineer", "Product Designer"
- The hero bio paragraph
- The 3 stat numbers (`data-count` on `.meta-num`) — years of experience, projects, clients
- Profile photo: replace `.profile-placeholder` block with `<img src="your-photo.jpg" />`

### 2. About (`#about`)
- Lead sentence
- 3 paragraphs about your story
- Info cards: Location, Currently, Education, Languages
- Resume button — link your resume PDF in `script.js` (`resumeBtn`) or just point its `href` directly

### 3. Expertise (`#expertise`)
- 6 expertise cards. Edit titles, descriptions, and skill pills.

### 4. Experience (`#experience`)
- Timeline entries with role, company, dates, and tags. Add or remove `<div class="timeline-item">` blocks as needed.

### 5. Work (`#work`)
- 6 project cards. Edit title, description, tech stack, year, and category (`data-category="web|data|mobile|open"`).
- Replace the colored gradient backgrounds with real screenshots: change `<div class="project-thumb-bg">` to `<img src="screenshot.jpg" />` and adjust styles accordingly.
- Update the `href` on `.project-action` links (live demo & code).

### 6. Testimonials
- 3 quotes — replace text and author name/role.

### 7. Contact (`#contact`)
- Update LinkedIn / GitHub handles
- Wire the form to a real backend. Options:
  - **Formspree**: change `<form>` action to your Formspree URL
  - **Netlify Forms**: add `data-netlify="true"` attribute
  - **EmailJS**: integrate via their JS SDK

### 8. Social Links
- Update URLs in the `<aside class="social-rail">` and footer.

### 9. Meta / SEO
- Update the `<title>` and `<meta name="description">` in `<head>`
- Add a favicon: `<link rel="icon" href="favicon.ico">`

## Theme Colors

Edit CSS variables in `styles.css` under `:root` to change the entire palette:

```css
--primary: #7c3aed;     /* purple */
--primary-2: #06b6d4;   /* cyan */
--accent: #f43f5e;      /* coral */
--gradient: linear-gradient(135deg, #7c3aed 0%, #06b6d4 50%, #10b981 100%);
```

## Hosting Later

When you're ready to put it online — any of these work for free:

- **Netlify**: drag-and-drop the `portfolio` folder at app.netlify.com
- **Vercel**: `vercel deploy`
- **GitHub Pages**: push to a repo, enable Pages in settings
- **Cloudflare Pages**: connect a Git repo

No build step required — it's pure HTML/CSS/JS.

## Browser Support

Modern browsers (Chrome, Firefox, Safari, Edge — last 2 versions). Mobile & desktop responsive.

---

Built with care. Replace everything in `[brackets]` and you're shipped.
