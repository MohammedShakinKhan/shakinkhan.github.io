# Arin Dev — Portfolio

A single-page developer portfolio built with plain HTML, Tailwind CSS (CDN), vanilla JavaScript, and Font Awesome icons. Free to host on GitHub Pages.

## Structure
```
portfolio/
├── index.html      # all page content & sections
├── style.css        # custom styles layered on Tailwind
├── script.js         # dark mode, mobile nav, active-link tracking, form
└── resume.pdf         # add your own resume file here (referenced by Download buttons)
```

## Customize
- Replace placeholder text (name, education, links, email, phone) in `index.html`.
- Swap project cards under `#projects` with your real projects and links.
- Add `resume.pdf` to the root folder so the Download Resume buttons work.
- Update social links: LinkedIn, GitHub, email.

## Making the contact form actually send emails
This is a static site with no backend, so right now the form just shows a confirmation message. To make it functional for free:
1. Sign up at [Formspree](https://formspree.io) (free tier) or [EmailJS](https://www.emailjs.com/).
2. Get your form endpoint / EmailJS keys.
3. In `script.js`, replace the `contactForm.addEventListener('submit', ...)` block with a `fetch()` call to your Formspree endpoint (or the EmailJS SDK call).

## Deploy to GitHub Pages (free)
1. Create a new GitHub repository, e.g. `arindev.github.io` (or any name).
2. Push these files to the repo's root (or a `main` branch).
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: go to **Settings → Pages**.
4. Under **Source**, select the `main` branch and `/ (root)` folder, then Save.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Tech used
- HTML5, CSS3, JavaScript (vanilla)
- Tailwind CSS via CDN
- Font Awesome 6 (CDN)
- Google Fonts — Poppins & Inter
- Dark/Light mode with `localStorage` persistence
