# SHUBHAM.OS V2.0 — Legendary Engineering Edition

Shubham Manoj Molke's personal engineering portfolio. An original operating system-inspired experience built entirely with HTML5 and CSS3: editorial typography, black surfaces, emerald orbital geometry and a recruiter-friendly professional profile.

## Run locally

Open `index.html` directly in a modern browser. Open `resume.html` for the dedicated print-friendly resume. There is no package installation, JavaScript, build command or runtime dependency. You can also use any installed static HTTP server; Python, if installed, supports `python -m http.server 8000`.

## Features

- 2.7-second CSS boot sequence, nonblocking reveal, 3D wireframe sphere, orbital rings, six-faced cube, particles and perspective grid.
- Responsive identity bento with the supplied profile photo and complete professional summary.
- Recruiter quick view linking to summary, education, skills, projects, internships, resume and email.
- Four capability cards: full-stack web, Java backend learning, mobile applications and AI-assisted software.
- Six projects, with detailed RescueTwin AI and House of Bethel case studies, SkillProof, responsive CSS architecture component maps and illustrative phone artwork.
- Nine technology categories with project-use, learning and exploration labels. No mastery percentages.
- Education, three concurrent ongoing project-based internships, engineering workflow, current-learning dashboard and developer roadmap.
- Engineering philosophy, visual terminal, manually maintained development log, credentials status, vision and native FAQ.
- Functional mailto, GitHub and LinkedIn links; supplied RescueTwin prototype URL and existing portfolio URL.
- Resume center with downloadable one-page PDF and print-friendly HTML preview.
- Accessible keyboard controls, visible focus, skip link, native disclosures, pause motion switch, reduced-motion and print styles.
- Semantic HTML, metadata, Open Graph text, SVG favicon and robots.txt. Zero scripts and no embedded third-party widgets.

## Folder structure

```text
shubham-os/
├── index.html
├── resume.html
├── README.md
├── robots.txt
├── assets/
│   ├── icons/favicon.svg
│   ├── images/shubham-molke.jpeg
│   ├── fonts/                       # reserved for licensed local fonts
│   └── resume/shubham-manoj-molke-resume.pdf
├── css/
│   ├── main.css
│   ├── variables.css
│   ├── reset.css
│   ├── typography.css
│   ├── layout.css
│   ├── components.css
│   ├── animations.css
│   ├── engineering.css
│   ├── responsive.css
│   ├── accessibility.css
│   └── resume.css
├── output/pdf/shubham-manoj-molke-resume.pdf
└── qa/                              # screenshots and JSON test results
```

`output/pdf/` contains the artifact copy of the same PDF served under assets/resume/. It and qa/ are optional deployment artifacts. No temporary browser profiles, test scripts or server scripts are part of the finished site.

## Design and CSS architecture

Custom properties in variables.css define the black/emerald palette, typography stacks, spacing, radii and easing. main.css imports nine compact source modules in order. Browsers cache the local files; no external stylesheets or font requests are required. If request overhead matters on your host, concatenate the imports in the same order into main.css.

Transforms and opacity handle most motion. Boot and typing effects also use clip-path. A sibling checkbox selector pauses continuous animation; entrance text and terminal content are made fully visible when paused. Reduced-motion removes the intro and animated effects. Scroll-driven heading animation is a progressive enhancement inside `@supports (animation-timeline: view())`. Ordinary content remains visible without that feature. Mobile layouts simplify particles and slow the sphere.

Project diagrams are semantic lists styled as component cards. They communicate the supplied technologies, not an independently verified deployment topology. Phone and dashboard-inspired artwork are explicitly illustrative. The terminal is a static profile demonstration, not a command interpreter.

## Authentic profile and project scope

Personal data follows the user's supplied professional profile: Shubham Manoj Molke; MCA Student, Full Stack Developer and Aspiring Software Engineer; shubham.molke.dev@gmail.com; GitHub CodeMolke; supplied LinkedIn and existing portfolio URLs. No phone number or private salary/career target appears.

- RescueTwin AI is an AI-assisted disaster monitoring prototype. Its documented scope combines computer vision, geographic visualization, authentication and real-time communication. Disaster prediction, drone dispatch and operational emergency coordination remain proposed functionality. No accuracy, latency, real-world readiness or usage claim is made.
- House of Bethel is a Flutter client project with Firebase Authentication, Supabase/PostgreSQL, Supabase Storage and Razorpay. No production release, live payment audit or user count is claimed.
- SkillProof is a MERN coding assessment platform project. No code editor, automated evaluation or recruiter feature is claimed without demonstrable implementation details.
- Luxury Automotive Experience and Image Gallery are Syntecxhub frontend internship projects. Their overall internship is ongoing; no completion certificate is claimed.
- SHUBHAM.OS is this HTML/CSS portfolio. JavaScript, React, Three.js and other technologies in the skills section are not used to implement this website.

The earlier CyberShield concept card was replaced with SkillProof to follow the updated six-project selection. Technology classification is conservative: project-use labels follow named stacks or this implementation; Java/backend topics are active learning; additional toolkit items without an explicit project association are marked Exploring. These are context labels, not proficiency ratings. A GitHub profile link is not evidence of a particular repository or contribution count.

### Education

- MCA — Pimpri Chinchwad University, 2025–2027, currently pursuing. No MCA CGPA is published.
- B.Sc. Computer Science — Smt. Chandibai Himathmal Mansukhani College, 2021–2024, CGPA 8.34/10.

### Internship information

All three programs run concurrently in December 2026–January 2027. They are ongoing, project-based internships, not consecutive periods of full-time employment:

- Syntecxhub — Frontend Developer Intern; personal portfolio, landing page and image gallery.
- CodeAlpha — Frontend Developer Intern; detailed deliverables not supplied.
- Codec Technologies — Full Stack Developer Intern; detailed deliverables not supplied.

Update completion labels only after confirmation. No unsupported certificates, testimonials, competition results, repository metrics or contribution streaks appear.

## Resume provenance and maintenance

No source resume PDF accompanied the profile-expansion attachment. A clean one-page PDF was therefore created from the authentic profile text, with email and professional links, no phone number, no editing instructions and no fabricated accomplishments. It is not a redacted copy of an unseen original document.

`resume.html` is the editable source, styled by css/resume.css. The PDF was printed from that source using installed Chromium because Python/ReportLab were unavailable. Windows PDF rendering produced a PNG of the actual PDF for visual inspection; the document has one page. `qa/resume-pdf-page-1.png` records that review.

To update the PDF, edit resume.html, open it in a browser, print to PDF at A4 with background graphics enabled, browser headers/footers disabled and the CSS page size honored. Save it over assets/resume/shubham-manoj-molke-resume.pdf and keep the output/pdf/ copy synchronized. Check the resulting page before publishing. The preview and PDF are manually synchronized; changing HTML does not automatically regenerate the PDF.

## Customization and missing assets

Edit content and links in index.html, visual tokens in variables.css and professional component styling in engineering.css. Preserve responsive and accessibility overrides. New projects should have a clear status, truthful stack, real destinations and a native details/summary case study.

Still missing: real application screenshots, individual repository URLs, public release links for projects other than RescueTwin, certificate files and licensed local font files. None are replaced by fake links or screenshots. Email, GitHub, LinkedIn, profile photo and a functional resume PDF are now present.

Space Grotesk, Inter and JetBrains Mono are named in the requested font stacks, with Arial/Consolas/system fallbacks. Font files were not supplied and external retrieval was unavailable. Add licensed WOFF2 files and `@font-face` with `font-display: swap` to activate them, then recheck wrapping. Include required licenses.

No final deployment origin for this upgraded folder is confirmed. The old portfolio link remains a supplied external destination, not an assertion of where these files are deployed. Canonical URL, og:url, absolute social image and sitemap remain deferred until the production origin is known. Current metadata provides a text social summary.

## Accessibility and browser compatibility

Semantic landmarks, one h1 per page, ordered headings, keyboard-operable native disclosures and navigation, visible focus, skip link, descriptive portrait alt text, explicit image dimensions, lazy loading, and global motion control are implemented. Decorative scenes are hidden from assistive technology. Email uses mailto; no fake contact form is included. The resume page works without scripting and prints as a conventional professional profile.

Designed with modern CSS and fallbacks for browsers without scroll-driven animation, mask-image or backdrop-filter. Actual testing covered installed Chromium only. WCAG 2.2 AA is a target, not a certification. Screen-reader, forced-colors and full cross-browser audits remain unverified. Some small decorative labels benefit from zoom.

## Actual testing — 5 December 2026

Latest results are in `qa/engineering-results.json` and `qa/engineering-static-results.json`. Earlier QA captures/results remain as historical checks of the preceding edition.

Passed checks:

- Chromium at 320, 375, 390, 480, 768, 1024, 1440 and 1920px, with main disclosures expanded: no horizontal overflow or inspected text/link/summary boxes outside the document width.
- Profile photo loads at every tested width.
- All in-page targets exist, no duplicate IDs, one h1 per HTML document, balanced HTML element nesting in a static structural check and balanced CSS braces.
- All referenced local HTML, CSS, image, favicon and resume resources return HTTP 200.
- Enter toggles mobile navigation, project case studies and FAQ disclosures.
- Motion switch pauses sphere animation. Reduced-motion removes intro, sphere and animated roadmap node effects.
- Zero scripts, event-handler attributes, javascript: destinations or phone links in either HTML page. Temporary JavaScript test tooling is removed from the delivered project.
- The actual generated PDF has one page; its rendered PNG was inspected for alignment, clipping and legibility.
- Desktop and mobile screenshots inspected for the project, technology, resume and contact experiences. Additional recruiter/workflow/hero captures are retained.

Earlier checks confirmed the first keyboard Tab reaches Skip to content. Primary color samples: muted text on carbon 7.37:1, white on black 20.38:1, button text on mint 12.90:1. Those samples pass AA normal-text contrast; layered surfaces still require a full audit.

External GitHub, LinkedIn, existing portfolio and RescueTwin URLs were attempted through the browsing tool but were inaccessible in this environment. This does not establish that the destinations are broken; external availability remains unverified. The mailto destination is syntactically checked, not sent or mailbox-tested.

Formal W3C HTML/CSS validation, Lighthouse scores, screen-reader behavior, sustained GPU performance, Firefox/Safari testing and a complete contrast audit are unverified. No 95+ score or formal compliance result is claimed.

## Deployment

### GitHub Pages

Commit index.html, resume.html, css/, assets/ and robots.txt. In repository Settings → Pages, choose your branch and root folder. Relative asset paths support a project subdirectory. qa/ and output/ may be omitted. After the actual URL is assigned, configure canonical/og:url and a sitemap with that origin.

### Vercel

Import the repository as a static site, choose Other for the framework preset, leave the build command empty and serve the repository root. No package installation or runtime is needed. Configure the real origin before adding absolute metadata. No deployment has been performed during this local update.

## Maintenance

Keep website, HTML resume and PDF aligned. Update internship status after confirmed completion, maintain learning labels, and add only genuine repository/demo links and credentials. Repeat responsive, keyboard, motion and local-link checks after changes. Copyright is maintained manually and currently reads 2026.

Final narrow-screen refinement: the 320px review revealed the illustrative House of Bethel headline overlapping the phone artwork. The narrow-screen headline and phone type were reduced and the final screenshot was inspected again. The dedicated resume preview also passed overflow checks at 320, 390, 768 and 1440px; results are in qa/resume-responsive-results.json.
