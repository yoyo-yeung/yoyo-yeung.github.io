# Yoyo Yeung — Software engineering portfolio

Static professional portfolio for Yoyo Yeung, a backend-focused software engineer with experience in API development, database-driven applications, cloud infrastructure and production AI features, and an MPhil in Computer Science and Engineering from HKUST.

The portfolio includes professional experience, technical skills, three application showcases (QueryBench, CareerLens and DayPilot), and an AutoBoost research showcase. Each project has a separate engineering case study with original documentation links and screenshots or research evidence.

**Production target:** https://yoyo-yeung.github.io/

## Local development

No build, package installation, API credentials, server-side application or external service is required. HTML, CSS and vanilla JavaScript are the deployable files.

From the repository root, start a local static file preview:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Stop the preview with Ctrl+C.

The server is only a local preview tool; GitHub Pages serves the production files directly.

## File structure

- `index.html` contains the homepage, profile information, project summaries, research, skills and contact links.
- `projects/` contains individual engineering case studies and source links.
- `css/main.css` contains shared layout, responsive styles and light/dark theme colours.
- `js/main.js` manages the optional theme preference.
- `assets/projects/gallery/` contains original full-resolution screenshots converted to lossless WebP.
- `assets/projects/thumbnails/` contains smaller responsive homepage preview images.
- `assets/social-preview.png` and `assets/favicon.svg` contain the social sharing image and site icon.
- `sitemap.xml`, `robots.txt` and `.nojekyll` support indexing and direct static publishing.

## Add or update a project

1. Review the project's current repository documentation. Confirm project features, technology, demo URL, source URL and any documented validation results.
2. Add or update its project card in the Projects section of `index.html`. Keep the description concise and include its engineering highlights, technology list, demo/source links and case study link.
3. Create a static case study in `projects/` using an existing page as a reference. Include the problem, solution, architecture, challenges, design trade-offs, documented outcomes and source links.
4. Copy original project screenshots into `assets/projects/gallery/`. Lossless WebP preserves screenshots without large PNG files. For homepage previews, create smaller WebP versions in `assets/projects/thumbnails/` and provide accurate `srcset`, `sizes`, dimensions and alternative text.
5. Update the new page's descriptive title, meta description, canonical URL, Open Graph and Twitter metadata, and add its canonical URL to `sitemap.xml`.
6. Preview on desktop and mobile, check links and screenshot loading, and verify both themes.

Keep research results separate from application demos, and use the original repositories as the source for technical claims and measured results.

## Update profile information

Edit the homepage hero, About, education, skills, professional experience and contact sections in `index.html`. Update its page metadata and Person structured data when relevant. The social preview graphic should reflect the current professional identity if it changes.

Use verified résumé and project information. Publish only approved professional contact details; a private email, telephone number, home address or CV must not be added without approval.

## GitHub Pages deployment

The repository was inspected on 29 December 2026. Its default branch is `master`, and the existing GitHub Pages configuration is:

| Setting | Observed value |
| --- | --- |
| Publishing source | Deploy from a branch |
| Branch | `master` |
| Directory | `/(root)` |
| Site URL | https://yoyo-yeung.github.io/ |
| HTTPS enforcement | Enabled |
| Build status | Built |
| Custom domain | None |

The empty `.nojekyll` file allows direct static file publishing. No custom GitHub Actions workflow or build tool is required.

Once the repository owner authorises publication:

1. Review the final local changes and commit them on the existing `master` branch (or review them on a pull request).
2. Push or merge the approved commit into `master`. The existing Pages publishing source will trigger deployment.
3. In the repository's **Settings → Pages**, confirm the source remains `master` and `/(root)`. Check the GitHub Pages deployment result in **Actions**.
4. Open https://yoyo-yeung.github.io/ after deployment and confirm the new homepage, all four case study pages, styles, screenshots, favicon, social preview image, `robots.txt` and `sitemap.xml` load.
5. Confirm the project demos still load at `/career-lens/`, `/chat-calender/` and `/query-bench/`. These are independently deployed project sites. Keep these paths reserved in the portfolio repository.

The portfolio uses no root-scoped service worker or route rewriting. The root robots file allows all project paths. See [GitHub Pages publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Final review (29 December 2026)

### Static site validation

- All five HTML pages were tested from a local static HTTP server at viewport widths of 320, 375, 650, 768, 1024 and 1440 pixels.
- Navigation, cross-page links, anchors, screenshots, theme persistence, JavaScript-disabled content and browser consoles passed. The static metadata/asset audit checked 31 same-origin references and the five canonical sitemap URLs.
- axe-core 4.14.1 checks for WCAG A/AA rules through WCAG 2.2 reported zero violations in all five pages at 375 and 1440 pixels, in both light and dark themes. Keyboard traversal, visible focus, working skip links and reduced-motion checks passed.
- All nine gallery images were verified against lossless conversions of the corresponding repository screenshots. Responsive homepage previews use approximately 98 KB total at tested desktop and mobile widths when all three are downloaded.
- No external runtime network requests, web font downloads or third-party runtime dependencies were observed.
- Local cold-cache Chromium measurements with simulated 150 ms latency and 1.6 Mbps download throughput recorded a largest contentful paint of approximately 0.49 seconds at 375 px / DPR 2 and 0.50 seconds at 1440 px / DPR 1, with CLS 0 in both. Approximately 78 KB and 135 KB of decoded initial page resources were loaded respectively. These are local lab measurements, and deployed-site performance may vary.
- JavaScript syntax and Git diff whitespace checks passed. There is no separate build command because the source is the static production output.

### External destinations and project evidence

| Destination | Review result |
| --- | --- |
| QueryBench | Demo and repository returned HTTP 200. Sample PostgreSQL dataset and query produced five results in a clean Chromium context. |
| CareerLens | Demo and repository returned HTTP 200. Built-in fictional workspace loaded 11 applications and the application table rendered in a clean Chromium context. |
| DayPilot | Demo and repository returned HTTP 200. Built-in sample calendar loaded six events in a clean Chromium context. |
| AutoBoost | Repository and evaluation results available (HTTP 200). The thesis title and author were reconfirmed against Crossref and the HKUST thesis defence record. |
| GitHub and project documentation | Public profile, repository listings and linked documentation returned HTTP 200. |
| LinkedIn | Supplied public profile URL retained. Automated HTTP request returned 999; profile content could not be independently checked. |
| Thesis DOI | DOI metadata confirmed the title, author and HKUST Library publisher. The DOI redirected to HKUST's institutional repository, but the landing-page request timed out after redirect. The university defence record returned HTTP 200. |

The project case studies describe the functionality and dated validation results recorded in the actual repositories. The live checks above are limited smoke tests; the full application test suites, optional AI providers, browser extension and AutoBoost experiments were not rerun as part of this portfolio review.

### Deployment status

The current public portfolio root returned HTTP 200 and rendered the previous project catalogue. This redesigned version was validated locally and is prepared for publishing, subject to the repository owner's explicit authorisation. The repository's existing default branch and Pages configuration were inspected without modification.

Post-deployment checks remain pending for the new portfolio, social share crawlers and the cross-project smoke tests. Safari, Firefox, physical mobile devices and screen-reader usability were not independently tested during this review.
