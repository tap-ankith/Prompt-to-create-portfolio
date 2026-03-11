# 🚀 Portfolio Website — Prompt-by-Prompt Build Guide

> A complete, step-by-step collection of AI prompts to build a **modern, minimal, responsive portfolio website** for a software engineer. Each prompt is self-contained and designed to be used sequentially with an AI code assistant.

---

## 📋 Table of Contents

1. [Base Structure & HTML Skeleton](#1-base-structure--html-skeleton)
2. [Hero Section — Modern Minimal with Night Mode](#2-hero-section--modern-minimal-with-night-mode)
3. [Slim Vertical Navigation Bar](#3-slim-vertical-navigation-bar)
4. [About Me Section — Profile & Clean Bio](#4-about-me-section--profile--clean-bio)
5. [Skills Section — Minimal, Data-Driven](#5-skills-section--minimal-data-driven)
6. [Interactive Timeline of Career Milestones](#6-interactive-timeline-of-career-milestones)
7. [Projects Section — Responsive Grid & Modals](#7-projects-section--responsive-grid--modals)
8. [Embedded YouTube Video — Responsive](#8-embedded-youtube-video--responsive)
9. [Testimonials Section — Minimal Cards](#9-testimonials-section--minimal-cards)
10. [AI Chat Interface Integration (Stub)](#10-ai-chat-interface-integration-stub)
11. [Contact Form with Email API Hook](#11-contact-form-with-email-api-hook)
12. [Footer — Social Links & Microcopy](#12-footer--social-links--microcopy)
13. [Responsive Design & Breakpoints](#13-responsive-design--breakpoints)
14. [Visual Enhancements & Finishing Touches](#14-visual-enhancements--finishing-touches)
15. [Final Testing, Performance, Debugging & Publishing](#15-final-testing-performance-debugging--publishing)

---

## How to Use This Guide

- **Use prompts sequentially** — each builds on the previous one.
- **Paste each prompt** into your preferred AI assistant (e.g., Antigravity, ChatGPT, Gemini, Copilot).
- **Replace placeholders** (photos, bio text, project data, API keys) as indicated by each prompt's inline comments.
- **Test after each step** before moving to the next — this prevents compounding layout or JS errors.

---

## 1. Base Structure & HTML Skeleton

> **Goal:** Establish the foundational HTML file with semantic structure, CSS variables, and a theme-toggle placeholder.

```
Create a single-page HTML file that defines a clean, modern portfolio for a software
engineer. Use semantic HTML (<header>, <nav>, <main>, <section>, <footer>) and include
commented placeholders for: hero, about, skills, timeline, projects, testimonials, chat,
contact. Provide a CSS-reset and a root-level CSS variables block for theme colors and
spacing. Add a placeholder button and markup for a night-mode toggle (implementation to
follow). Keep markup minimal and well-commented.
```

**What you'll get:**
- Single `index.html` with semantic landmarks
- CSS custom properties block (`--color-bg`, `--color-text`, `--accent`, etc.)
- CSS reset for consistent cross-browser rendering
- Commented `<!-- SECTION: ... -->` placeholders throughout

---

## 2. Hero Section — Modern Minimal with Night Mode

> **Goal:** Create a visually striking landing section with night-mode support baked in.

```
Build a hero section with large, readable type and a concise tagline. Layout should use
CSS Grid/Flexbox, center content vertically, and include a small call-to-action (view
projects / contact). Use a subtle tech-oriented background (gradient, soft geometric
lines, or blurred circuit pattern — accept user-provided image). Implement night mode
using prefers-color-scheme plus a JS toggle that flips a data-theme attribute on <html>
(include both CSS and JS hooks). Add accessible ARIA labels and concise comments.
```

**What you'll get:**
- Full-viewport hero with centered grid layout
- CTA buttons linking to `#projects` and `#contact`
- `prefers-color-scheme` media query + `data-theme="dark"` JS toggle
- ARIA `role`, `aria-label` on interactive elements

> **💡 Tip:** Swap in your own background image by replacing the CSS `background-image` URL noted in the comments.

---

## 3. Slim Vertical Navigation Bar

> **Goal:** Build a compact, accessible, icon-labelled navigation sidebar.

```
Design a slim vertical nav on the left edge for desktop and a top/hamburger nav for
mobile. Include items: Home, About, Skills, Timeline, Projects, Testimonials, Chat,
Contact. Use icon + label pairs (SVG icons inline), clear focus states, keyboard
navigation, and ARIA attributes. Style should be minimal — small shadows, subtle
separators, compact spacing — and responsive: collapsible on small screens.
```

**What you'll get:**
- Fixed vertical sidebar (60–80px wide) on desktop
- Hamburger menu toggle on mobile with slide-in drawer
- Inline SVG icons with `aria-hidden="true"` and visible text labels
- Full keyboard navigation (`Tab`, `Enter`, `Escape` for hamburger close)

> **💡 Tip:** Replace the generic SVG icon paths with icons from [Heroicons](https://heroicons.com) or [Feather Icons](https://feathericons.com) to match your personal brand.

---

## 4. About Me Section — Profile & Clean Bio

> **Goal:** Introduce yourself with a polished two-column layout featuring photo and bio.

```
Create an 'About' section with a circular profile photo, short professional bio (2–3
sentences), and a bullet list of career highlights. Use a two-column layout (image + text)
that collapses to one column on mobile. Keep typography restrained, spacing generous, and
include a short accessible caption under the photo. Provide comments indicating where to
replace photo and update bio.
```

**What you'll get:**
- `<figure>` + `<figcaption>` for accessible photo markup
- Two-column CSS Grid collapsing to single column at mobile breakpoint
- Bullet list of career highlights with semantic `<ul>` structure
- Placeholder `<!-- REPLACE: profile photo src -->` comments

> **💡 Tip:** Use a square image cropped to your face — the CSS will apply `border-radius: 50%` automatically.

---

## 5. Skills Section — Minimal, Data-Driven

> **Goal:** Display your tech stack visually with animated progress bars driven by CSS variables.

```
Implement a 'Skills' section that lists core competencies (languages, frameworks, tools)
as compact chips and horizontal progress bars. Use CSS custom properties for bar colors and
values; include small numeric indicators (percent or level). Keep visuals flat and
minimal, with micro-interactions (bar animate on scroll). Add inline comments explaining
how to change a skill or value.
```

**What you'll get:**
- Skill chips grid (pill-shaped tags for quick scanning)
- Horizontal progress bars with `--skill-level` CSS variable controlling fill width
- IntersectionObserver-driven scroll-triggered animation
- Comments marking exactly where to add/remove skills

> **💡 Tip:** Group skills into categories (`Languages`, `Frameworks`, `Tools`, `Cloud`) using `<fieldset>` or heading + group pattern for better readability.

---

## 6. Interactive Timeline of Career Milestones

> **Goal:** Showcase your education and work history as an elegant vertical timeline.

```
Build a vertical timeline component presenting education and career milestones as clean
cards with date, title, and short description. Use a single-column flow on mobile and a
staggered two-column layout for wider screens. Add subtle CSS transitions on hover and
reveal animations on scroll (no external libraries). Ensure each timeline item is semantic
and keyboard-focusable.
```

**What you'll get:**
- Vertical center-line with alternating left/right cards on desktop
- Cards with `date`, `role/degree`, `organisation`, and `description` fields
- Scroll-reveal via `IntersectionObserver` (no GSAP or AOS dependency)
- Keyboard-focusable cards with visible focus rings

> **💡 Tip:** Order entries from **most recent to oldest** so recruiters see your latest experience first.

---

## 7. Projects Section — Responsive Grid & Modals

> **Goal:** Showcase your best work in a card grid with detailed modals.

```
Create a responsive grid of project cards (thumbnail, title, short tag-line). Cards open
a focused modal or link to an external page when clicked. Modal should include project
description, tech stack (as tags), links (live / repo), and screenshots. Style cards with
consistent padding, subtle elevation, and smooth hover transforms. Include comments showing
where to wire each card to its details.
```

**What you'll get:**
- CSS Grid of project cards (auto-fill, minmax columns)
- Modal overlay with `aria-modal`, `role="dialog"`, focus trap, and `Escape` to close
- Tech stack tags, live-demo link, and GitHub repo link per project
- `<!-- PROJECT: Replace with your project data -->` comments

> **💡 Tip:** Use `loading="lazy"` on project thumbnail `<img>` tags for better initial page performance.

---

## 8. Embedded YouTube Video — Responsive

> **Goal:** Add a responsive, accessible video embed section for a demo or intro video.

```
Add a dedicated section for an embedded YouTube video (portfolio highlight or demo). Make
the video responsive using an aspect-ratio container or CSS padding trick. Provide caption
text and title attributes; ensure keyboard and screen-reader accessibility for playback
controls. Include comments explaining how to swap the video URL.
```

**What you'll get:**
- Responsive `16:9` iframe wrapper using `aspect-ratio: 16/9` or padding-top trick
- `title` attribute on `<iframe>` for screen reader announcement
- `loading="lazy"` on the iframe embed
- `<!-- REPLACE: YouTube video ID -->` comment for easy swapping

> **💡 Tip:** Use YouTube's privacy-enhanced domain `https://www.youtube-nocookie.com/embed/VIDEO_ID` to avoid third-party tracking cookies on page load.

---

## 9. Testimonials Section — Minimal Cards

> **Goal:** Build social proof into the portfolio with clean, readable quote cards.

```
Implement a testimonials area using compact cards with quote text, name, role, and small
avatar. Cards should align in a simple grid on desktop and a swipeable stack on mobile.
Use subtle shadows, rounded corners, and restrained typography to maintain the minimal
aesthetic. Provide sample content and comments about sourcing real testimonials.
```

**What you'll get:**
- Grid of `<blockquote>` cards with author `<cite>` and avatar `<img>`
- Mobile: horizontally scrollable card strip (swipeable via touch)
- Subtle `box-shadow` and `border-radius` styling
- Sample placeholder testimonials with replacement comments

> **💡 Tip:** Reach out to former colleagues, managers, or professors for short 1–2 sentence quotes. LinkedIn recommendations are a great source.

---

## 10. AI Chat Interface Integration (Stub)

> **Goal:** Add an interactive chat widget that's ready to be wired to a real AI backend.

```
Create a lightweight chat UI: message list, input field, send button. Build basic JS to
append user messages and simulated responses for demo. Structure code so developers can
replace the mock-response function with an API call (leave clear comment and placeholder
where to call OpenAI or other backends). Ensure the chat is accessible (labels,
enter-to-send) and the UI follows the same minimalist visual language.
```

**What you'll get:**
- Chat panel with scrollable message list, text input, and send button
- JS function `simulateResponse()` returning mock replies
- Clear `// TODO: Replace with API call` comment block ready for OpenAI / Gemini integration
- `Enter` key submission + `aria-label` on the input field

> **💡 Tip:** To connect to a real backend, replace `simulateResponse()` with a `fetch()` call to your serverless function (Vercel, Netlify Functions, or Cloudflare Workers).

---

## 11. Contact Form with Email API Hook

> **Goal:** Provide visitors a way to reach you with client-side validation and API-ready submission.

```
Add a contact form with Name, Email, Subject (optional), Message, and a clear submit
button. Validate inputs client-side (email format, required fields) and show inline
errors. Include a commented placeholder in JS indicating where to call a server endpoint
or email service (e.g., Resend API, serverless function). On successful submit show an
unobtrusive confirmation banner; handle error states gracefully.
```

**What you'll get:**
- Form with `name`, `email`, `subject` (optional), `message` fields
- Real-time inline validation with accessible `aria-describedby` error messages
- Success/error banner with smooth fade-in animation
- `// TODO: Replace with your email API endpoint` comment block

> **💡 Tip:** Use [Resend](https://resend.com), [EmailJS](https://emailjs.com), or [Formspree](https://formspree.io) for a serverless contact form — no backend required.

---

## 12. Footer — Social Links & Microcopy

> **Goal:** Close the page with professional social links and a polished micro-copy footer.

```
Design a compact footer containing SVG social icons (GitHub, LinkedIn, Twitter/Threads,
Email), each with aria-label. Include a short copyright line and a subtle link to the
resume (PDF). Keep spacing consistent and ensure icons are keyboard-focusable with visible
focus outlines.
```

**What you'll get:**
- Icon row: GitHub, LinkedIn, Twitter/Threads, Email — all inline SVG
- `aria-label="Visit my GitHub profile"` on each icon link
- Copyright line with dynamically set year via JS (`new Date().getFullYear()`)
- Resume PDF download link with `download` attribute

> **💡 Tip:** Host your resume PDF in the same repo (e.g., `/assets/resume.pdf`) so it's always the latest version when you push an update.

---

## 13. Responsive Design & Breakpoints

> **Goal:** Ensure the site looks and behaves perfectly across mobile, tablet, and desktop.

```
Apply responsive rules for mobile, tablet, and desktop: stack columns on small screens,
convert vertical nav to collapsible hamburger, adjust typography scale via CSS clamp or
variables, and adapt grid columns for projects and testimonials. Provide explicit
media-query breakpoints (mobile-first approach) and comments describing each breakpoint's
purpose.
```

**What you'll get:**
- Mobile-first CSS with breakpoints at `480px`, `768px`, `1024px`, `1280px`
- `font-size: clamp(min, preferred, max)` for fluid type scaling
- Grid column adjustments (`1 → 2 → 3` columns) per breakpoint
- Hamburger nav replaces sidebar on screens below `768px`

**Breakpoint Reference:**

| Breakpoint | Target Device       | Key Changes                          |
|------------|---------------------|--------------------------------------|
| `< 480px`  | Small mobile        | Single column, full-width cards      |
| `480–767px`| Large mobile        | Hamburger nav, stacked about section |
| `768–1023px`| Tablet             | 2-column project grid, side nav shown|
| `≥ 1024px` | Desktop/Laptop      | Full sidebar, 3-column grid          |
| `≥ 1280px` | Large desktop       | Max-width container centered         |

---

## 14. Visual Enhancements & Finishing Touches

> **Goal:** Polish the UI to a premium, modern minimal standard with micro-interactions.

```
Add refined UI touches consistent with modern minimal tech: CSS variables for theme
control, soft elevation (subtle shadows), consistent 8px spacing scale, muted color
palette (monochrome + 1 accent), micro-interactions (hover, focus, reveal on scroll),
and hardware-accelerated transforms. Avoid heavy textures or pixelation — favor clarity
and legibility. Comment CSS to explain each effect and why it aids usability.
```

**What you'll get:**
- 8px base spacing scale applied consistently throughout
- `box-shadow` utility classes for 3 elevation levels (flat, raised, floating)
- `transform: translateY()` hover lifts on cards (hardware-accelerated with `will-change`)
- Scroll-reveal class toggled via `IntersectionObserver`
- Color palette: near-black/white base + 1 accent (e.g., `#6C63FF` purple or `#00D2FF` cyan)

**Suggested CSS Variable Palette:**
```css
:root {
  --color-bg:       #0f0f12;
  --color-surface:  #1a1a22;
  --color-text:     #e8e8f0;
  --color-muted:    #7a7a9a;
  --color-accent:   #6c63ff;
  --color-border:   #2e2e3e;
  --radius-sm:      4px;
  --radius-md:      8px;
  --radius-lg:      16px;
  --shadow-sm:      0 1px 3px rgba(0,0,0,0.3);
  --shadow-md:      0 4px 12px rgba(0,0,0,0.4);
  --shadow-lg:      0 8px 32px rgba(0,0,0,0.5);
}
```

---

## 15. Final Testing, Performance, Debugging & Publishing

> **Goal:** Validate, optimize, and deploy the portfolio to a live URL.

```
Provide a checklist to test the site across browsers and devices: navigation, focus
states, form submission, video embed, modal accessibility, and chat stub. Include
performance tips (optimize images, use loading="lazy", minify CSS/JS), accessibility
checks (contrast, ARIA, keyboard navigation), and deploy steps for GitHub Pages (or a
simple static host), including a short git workflow and build commands. Annotate where to
add environment variables or server endpoints before publishing.
```

**What you'll get:**
- QA checklist covering functionality, accessibility, and cross-browser behavior
- Performance optimization checklist
- Step-by-step GitHub Pages deployment instructions
- Notes on where to inject environment variables for API keys

---

### 🚀 GitHub Pages Deployment

```bash
# 1. Initialize git repository (if not already done)
git init
git add .
git commit -m "Initial portfolio commit"

# 2. Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main

# 3. Enable GitHub Pages
# → Go to repo Settings → Pages → Source: "Deploy from branch" → Branch: main / root

# 4. Your site will be live at:
# https://YOUR_USERNAME.github.io/YOUR_REPO/
```

> **⚠️ Before Publishing:** Remove or environment-variable-protect any API keys. Do **not** hardcode secrets (OpenAI keys, Resend API keys) in client-side JS.

---

## 🗂️ Recommended File Structure

```
portfolio/
├── index.html              # Single-page app entry point
├── css/
│   └── style.css           # All styles (variables, reset, sections)
├── js/
│   ├── main.js             # Theme toggle, nav, scroll-reveal
│   ├── chat.js             # Chat stub (replace with API)
│   └── contact.js          # Form validation & submission
├── assets/
│   ├── profile.jpg         # Your profile photo
│   ├── resume.pdf          # Downloadable resume
│   └── projects/           # Project thumbnails
│       ├── project-1.png
│       └── project-2.png
└── README.md
```

---

## 📚 Recommended Resources

| Resource | Purpose |
|----------|---------|
| [Heroicons](https://heroicons.com) | SVG icons for nav and footer |
| [Google Fonts — Inter](https://fonts.google.com/specimen/Inter) | Primary typeface |
| [Resend](https://resend.com) | Serverless contact form email API |
| [Squoosh](https://squoosh.app) | Image compression and WebP conversion |
| [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) | Performance & accessibility auditing |
| [WAVE](https://wave.webaim.org) | Accessibility evaluation tool |
| [GitHub Pages Docs](https://pages.github.com) | Free static hosting |
| [Formspree](https://formspree.io) | Alternative contact form backend |

---
