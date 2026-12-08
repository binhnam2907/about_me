# Le Nguyen Binh Nam — Personal Website

Single-page profile for a Senior AI Engineer: selected results, experience, research and publications, projects, skills and education. Plain HTML and CSS, no build step. Follows the system light/dark setting.

Live at **https://binhnam2907.github.io/about_me/** (GitHub Pages, `main` branch).

## Structure

```
.
├── index.html                       # The whole page
├── assets/css/style.css             # Styles (color and type tokens at the top)
├── img/portrait.jpg                 # Hero photo (4:5, 720×900)
├── cv/LNBN-Senior-AI-Engineer.pdf   # CV linked from the nav, hero and footer
└── README.md
```

## Updating

- **CV**: replace `cv/LNBN-Senior-AI-Engineer.pdf`. If the filename changes, update the 3 links in `index.html`.
- **Results**: the six before → after figures live in the `#results` section.
- **Experience / publications**: each entry is an `<article class="row">`; wrap numbers in `<span class="m">` to get the metric style.
- **Colors and fonts**: edit the tokens in the `:root` block of `style.css` (dark values are repeated in the `prefers-color-scheme: dark` block and the `[data-theme="dark"]` block; keep both in sync).
- **Career timeline**: segment positions in the `#experience` timeline are months since Jan 2023 ÷ 48 (25% per year). The "now" end is set to Dec 2026; move it and widen the axis when the year changes.
