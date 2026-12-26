# smritisreeram.github.io

Minimalist single-page academic researcher homepage for **Smriti Sreeram**, built with pure static HTML and CSS for GitHub Pages (`https://smritisreeram.github.io/`).

## Structure

```text
.
├── index.html                 # Single-page academic homepage
├── style.css                  # Responsive + print-ready stylesheet
├── resume.pdf                 # Linked CV / resume
├── assets/
│   ├── favicon.svg            # "SS" monogram favicon (#0f766e)
│   ├── thumb-mondrian.svg     # Thumbnail graphic for Paper 1
│   ├── thumb-wifi6.svg        # Thumbnail graphic for Paper 2
│   └── photo.jpg              # (Optional: add headshot here, then uncomment .hero-photo)
└── README.md
```

## Quick Customization Notes

1. **CV link**: Currently points to `./resume.pdf`. If you later replace it with `cv.pdf`, update the `href` in `.profile-links` inside `index.html`.
2. **Optional headshot (`./assets/photo.jpg`)**:
   - Place a clean square portrait image at `assets/photo.jpg` (recommended `400×400` px or larger).
   - Open `index.html` and uncomment the `<div class="hero-photo">...</div>` block. While omitted, the header automatically spans full width cleanly.
3. **Optional academic profiles**:
   - Commented link templates for **Google Scholar** and **ORCID** are included in `.profile-links` inside `index.html`.

## Local Preview

No build step is required. Open `index.html` directly in a browser or serve locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
