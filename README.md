# 🚀 Build Your Portfolio Website with AI — A Step-by-Step Prompt Guide

> **Who is this for?**
> This guide is made for **students and freshers** who want to build a professional portfolio website using AI (like Claude). You don't need to be an expert coder. Just follow the prompts in order, answer the questions the AI asks you, and you'll have a complete, working portfolio by the end.

---

## 📖 Table of Contents

1. [How This Guide Works](#how-this-guide-works)
2. [What You'll Build](#what-youll-build)
3. [Before You Start — Checklist](#before-you-start--checklist)
4. [Prompt 1 — Foundation, Hero Section & Night Mode](#prompt-1--foundation-hero-section--night-mode)
5. [Prompt 2 — Navigation Bar](#prompt-2--navigation-bar)
6. [Prompt 3 — About Me & Skills Sections](#prompt-3--about-me--skills-sections)
7. [Prompt 4 — Projects Section with Flip Cards & Modal](#prompt-4--projects-section-with-flip-cards--modal)
8. [Prompt 5 — Contact Form, Footer & Final Polish](#prompt-5--contact-form-footer--final-polish)
9. [Tips for Getting the Best Results](#tips-for-getting-the-best-results)
10. [Frequently Asked Questions](#frequently-asked-questions)

---

## How This Guide Works

This guide contains **5 prompts**. Each prompt builds one part of your portfolio website on top of the previous one.

```
Prompt 1 → Prompt 2 → Prompt 3 → Prompt 4 → Prompt 5
Foundation   Navbar     About +    Projects   Contact +
+ Hero                  Skills                Footer
```

**Important rules to follow:**

- ✅ Use all 5 prompts **in the same chat conversation** — don't start a new chat between prompts
- ✅ When the AI asks you questions, **answer every single one** before it generates code
- ✅ Copy the code the AI gives you exactly into your files
- ✅ After each prompt, **open the files in a browser** to check everything looks right
- ❌ Don't skip a prompt — each one depends on the previous

---

## What You'll Build

By the end of this guide you will have a **complete portfolio website** with these pages and features:

| Section | What it contains |
|---|---|
| **Hero** | Your name, role, tagline, Download Resume button |
| **Navigation** | Smooth sidebar nav on desktop, hamburger menu on mobile |
| **About** | Your photo, bio, and career highlights |
| **Skills** | All your skills displayed as icon chips |
| **Projects** | Flip cards with project details and a popup modal |
| **Contact** | A working contact form with validation |
| **Footer** | Social media links, copyright, resume download |

**Bonus features included:** Night/Dark mode toggle, smooth scroll animations, keyboard accessibility, and mobile-responsive design.

---

## Before You Start — Checklist

Gather this information before you begin. Having it ready will make the process much faster.

- [ ] Your **full name**
- [ ] Your **job title** (e.g., "Frontend Developer", "Computer Science Graduate")
- [ ] A short **tagline** — one sentence about yourself (e.g., "I build clean, fast web apps")
- [ ] Your **tech stack** (e.g., "React, Node.js, Python, MySQL")
- [ ] Your **resume** saved as a PDF file (e.g., `resume.pdf`)
- [ ] Your **email address**
- [ ] Your **GitHub profile URL**
- [ ] Your **LinkedIn profile URL**
- [ ] A **profile photo** (e.g., `photo.jpg`) — put it in the same folder as your HTML file
- [ ] Details for **2–4 projects** you've built (title, description, tech used, GitHub/live links)
- [ ] A preferred **color theme** in mind

> 💡 **Tip for freshers:** Don't have projects yet? Include college assignments, mini-projects, or anything you've built while learning — they all count!

---

## Prompt 1 — Foundation, Hero Section & Night Mode

### What this prompt does

This is the **starting point**. It creates the base HTML structure, the hero section (the first big screen visitors see), and the night mode toggle. After running this prompt you will have three files: `index.html`, `style.css`, and `main.js`.

### Files created after this prompt

```
your-portfolio/
├── index.html      ← main HTML file
├── style.css       ← all your styles
├── main.js         ← all your JavaScript
└── photo.jpg       ← (you add this manually)
```

### What the AI will ask you

The AI will ask for your name, tagline, role, tech stack, resume link, email, GitHub URL, LinkedIn URL, color scheme preference, and profile photo filename. **Answer all of them before the AI generates any code.**

### ⬇️ Copy and paste this prompt

```
Before generating any code, ask the user for the following details and wait for their response:

1. Full name
2. Job title / role (e.g., "Frontend Developer", "Full Stack Engineer")
3. Tagline or one-line bio (e.g., "I build fast, accessible web experiences")
4. Tech stack summary (e.g., "React, Node.js, Python")
5. Resume PDF filename or URL (e.g., "resume.pdf" or a Google Drive link)
6. Email address
7. GitHub profile URL
8. LinkedIn profile URL
9. Preferred color scheme: ask them to pick one — "Blue & White", "Dark Charcoal & Teal", "Purple & Cream", or "Custom (provide hex codes)"
10. Profile photo filename (e.g., "photo.jpg") or confirm they will use a placeholder

Once the user provides all details, generate the following — do not use any placeholder text like [Your Name] or [Your Tagline]; use the actual values the user gave:

Generate a single complete HTML file with the following:

STRUCTURE:
- Use semantic HTML5 elements: <header>, <nav>, <main>, <section id="hero">, <section id="about">, <section id="skills">, <section id="projects">, <section id="education">, <section id="contact">, <footer>
- Each section must have an id matching its name for scroll navigation
- Link one external stylesheet: style.css (do not embed styles)
- Link one external script: main.js (do not embed scripts)
- Well-commented code showing what each section is for

CSS (style.css — generate this as a separate file):
- CSS reset (box-sizing, margin, padding, font defaults)
- :root block with CSS variables for:
  - --color-primary, --color-secondary, --color-bg, --color-text, --color-accent
  - --space-xs, --space-sm, --space-md, --space-lg, --space-xl
  - --font-heading, --font-body
  - --radius-sm, --radius-md, --radius-lg
  - --transition-speed
- [data-theme="dark"] block that overrides the color variables for dark mode
- Both light and dark themes must use the color scheme the user chose
- Smooth scroll behavior on <html>
- Base typography styles using the variables

HERO SECTION (inside #hero):
- Full viewport height (100vh) hero area
- Large <h1> with the user's actual full name
- <p class="tagline"> with their actual tagline
- A second line showing their role/title
- A subtle tech-pattern SVG background (grid dots or circuit lines) — generate it as an inline SVG or CSS background pattern, do NOT reference an external image
- Two side-by-side CTA buttons:
  1. "Download Resume" — an <a> tag with href pointing to the user's resume filename/URL, download attribute set, styled as a filled primary button
  2. "Contact Me" — a smooth-scroll anchor link to #contact, styled as an outlined secondary button
- Use CSS Flexbox or Grid to center all hero content both horizontally and vertically
- Hero should look polished on both desktop and mobile

NIGHT MODE:
- Detect system preference using prefers-color-scheme: dark in CSS
- Add a toggle button in the top-right corner of the header with a sun/moon SVG icon (inline SVG, no external library)
- In main.js, write a JS toggle that:
  - Reads current data-theme attribute on <html>
  - Flips between "light" and "dark"
  - Saves preference to localStorage
  - On page load, reads localStorage and applies saved theme before paint (add this as an inline <script> at the very top of <body> to avoid flash)
- Toggle button must have aria-label="Toggle dark mode" and be keyboard accessible

ACCESSIBILITY:
- All interactive elements have visible focus outlines (never remove outline without a custom replacement)
- Correct heading hierarchy starting from <h1>
- lang="en" on <html>
- Meta viewport and charset tags present
- Each section has an aria-label or aria-labelledby pointing to its heading

OUTPUT FORMAT:
Provide three separate code blocks clearly labeled:
1. index.html
2. style.css
3. main.js (only theme toggle logic for now — other JS will be added in later prompts)

Do not abbreviate or truncate any file. Output every line of every file in full.
```

### ✅ After this prompt — what to check

- Open `index.html` in your browser
- You should see your name, tagline, and two buttons in a full-screen hero section
- Click the sun/moon icon — the page should switch between light and dark mode
- Click "Download Resume" — your resume should download
- Click "Contact Me" — it should scroll down (to an empty section for now)

---

## Prompt 2 — Navigation Bar

### What this prompt does

Adds a **navigation sidebar** on desktop and a **hamburger menu** on mobile. The nav highlights whichever section you're currently reading as you scroll.

### What the AI will ask you

The AI will confirm: which sections to include, whether you want the nav on the left side or top, and whether to show icons only, labels only, or both.

### ⬇️ Copy and paste this prompt

```
Do not generate any code yet. First ask the user:

1. Confirm the section names they want in the nav — default is: Home, About, Skills, Projects, Education, Contact. Should any be removed or renamed?
2. Do they want the desktop nav on the LEFT side (vertical sidebar) or TOP (horizontal bar)?
3. Should the nav show only icons, only labels, or both icons + labels?

Wait for confirmation, then proceed.

Now add a fully responsive navigation system to the existing index.html and style.css files from the previous step. Do not rewrite the entire files — output only the specific additions and modifications needed, clearly marked with comments like /* ADD THIS */ or <!-- REPLACE THIS SECTION -->.

DESKTOP NAV (min-width: 768px):
- Slim vertical sidebar fixed to the left edge of the viewport
- Width: ~64px collapsed (icons only) and ~200px expanded (icons + labels)
- Expands on hover using CSS transition (width + opacity of labels)
- Nav items in order: Home, About, Skills, Projects, Education, Contact
- Each item is an <a> tag wrapping an inline SVG icon + <span> label
- Use these inline SVG icons (draw them yourself, do not reference any icon library):
  - Home: a simple house shape
  - About: a person silhouette
  - Skills: a gear/cog
  - Projects: a grid of four squares
  - Education: a graduation cap
  - Contact: an envelope
- Active section highlight: when a section is in the viewport, its nav item gets an --color-accent left border and a background tint
- Use IntersectionObserver in main.js to detect which section is active and add/remove an .active class on the corresponding nav item
- All links are smooth-scroll anchor links (#about, #skills, etc.)
- The sidebar must NOT overlap page content — the <main> element must have margin-left equal to the sidebar width

MOBILE NAV (max-width: 767px):
- Sidebar is hidden completely
- A hamburger button appears in the top-right corner (three horizontal lines SVG, inline)
- Clicking hamburger slides in a full-width overlay nav from the top (or side — whichever the user chose)
- Overlay shows all nav items as large, tappable rows (minimum 48px touch target height)
- Clicking any nav item closes the overlay and smooth-scrolls to the section
- Clicking outside the overlay or pressing Escape also closes it
- Hamburger button changes to an X icon when nav is open

ACCESSIBILITY:
- Nav element has role="navigation" and aria-label="Main navigation"
- Hamburger button has aria-expanded="true/false" toggled by JS
- Hamburger button has aria-controls pointing to the mobile menu id
- All nav links have clear :focus-visible styles (colored outline, not just the browser default)
- Keyboard users can Tab through all nav items; pressing Enter or Space activates links
- Overlay traps focus when open (Tab cycles only within the open menu)

STYLING RULES:
- No box shadows heavier than 0 2px 8px rgba(0,0,0,0.12)
- Use --color-bg, --color-text, --color-primary, --color-accent from the :root variables defined in Prompt 1
- Transitions: use --transition-speed variable for all animation durations
- Active nav item styling must work correctly in both light and dark themes

OUTPUT FORMAT:
Provide clearly labeled diffs or additions for:
1. index.html — show only the nav HTML block to add/replace
2. style.css — show only the new nav-related CSS rules to append
3. main.js — show only the new JS to append (IntersectionObserver + hamburger toggle)

Do not reprint unchanged code. Do not truncate any of the additions.
```

### ✅ After this prompt — what to check

- A slim sidebar should appear on the left on desktop
- Hover over the sidebar — it should expand to show labels
- Scroll down the page — the active section's nav item should highlight
- Resize your browser to be narrow (mobile size) — the sidebar disappears and a hamburger icon appears
- Click the hamburger — a menu overlay should slide in
- Press `Escape` — the menu should close

---

## Prompt 3 — About Me & Skills Sections

### What this prompt does

Adds your **About Me section** with a blob-shaped profile photo and bio, and a **Skills section** with chip-style badges for every skill you have.

### What the AI will ask you

The AI will ask for your bio (2–3 sentences), your career highlights (3–5 bullet points), your photo filename, and your full list of skills organized by category.

> 💡 **Tip:** Write your bio in first person and keep it to 2–3 sentences. Example: *"I'm a final-year Computer Science student passionate about building web apps. I love working with React and Python. I'm looking for my first full-time role as a frontend developer."*

### ⬇️ Copy and paste this prompt

```
Before generating anything, ask the user for:

ABOUT SECTION:
1. Professional bio — ask them to write 2–3 sentences describing who they are and what they do. Do not write this for them.
2. Three to five career highlights or achievements as bullet points (e.g., "Built a React app serving 10k users", "Open source contributor to XYZ")
3. Their profile photo filename (e.g., "profile.jpg") — confirm they will place it in the same folder as index.html

SKILLS SECTION:
4. List all their skills grouped into categories. Ask them to provide it in this format:
   - Category name → comma-separated skills
   - Example: "Languages → JavaScript, Python, C++" / "Frameworks → React, Express, Django" / "Tools → Git, Docker, Figma"
5. For each skill, do they want a small recognizable icon? Options: "Yes — use SVG icons from SimpleIcons CDN (https://cdn.simpleicons.org/[skillname])", "Yes — draw minimal inline SVG icons", or "No icons, chips only"

Wait for all answers, then proceed.

Add the About and Skills sections to the existing project. Output only the additions needed.

ABOUT SECTION (#about):
- Two-column layout on desktop using CSS Grid: left column = photo, right column = text
- Collapses to single centered column on mobile (max-width: 600px)
- Profile photo:
  - Displayed in a blob shape using CSS clip-path (generate a smooth multi-point polygon that looks organic/blob-like — do not use border-radius alone)
  - The blob shape must be different from a simple circle
  - Add a subtle border using outline or box-shadow in --color-accent
  - <figure> wrapper with <figcaption> showing the user's name and title (use the values from Prompt 1)
  - If photo is missing, show a CSS-only fallback with the user's initials centered in the blob
- Text column:
  - <h2>About Me</h2> using heading hierarchy
  - Bio paragraph using the exact text the user provided
  - Unordered list of career highlights the user provided — each <li> gets a small inline SVG checkmark icon in --color-accent
- Section padding uses --space-xl top and bottom
- Add a subtle background tint to the about section to visually separate it from hero

SKILLS SECTION (#skills):
- <h2>Skills</h2> heading
- Organize skills into the categories the user provided
- Each category has a <h3> sub-heading
- Skills rendered as compact pill/chip elements (<span class="chip">)
- Each chip contains:
  - If user chose SimpleIcons CDN: <img> tag using https://cdn.simpleicons.org/[normalized-skill-name] with width/height of 16px, alt="[skill name] icon"
  - If user chose inline SVG: a minimal hand-drawn SVG approximating the skill's logo
  - If no icons: chip text only
- Chip styling: rounded (--radius-lg), background using --color-primary at 10% opacity, border 1px solid --color-primary at 30% opacity, text in --color-text, padding --space-xs --space-sm
- Chips wrap naturally using flexbox with gap: --space-xs
- Chips have a subtle scale(1.05) hover transform
- Dark mode: chip colors adapt automatically via the CSS variables

ACCESSIBILITY & CODE QUALITY:
- About section: <figure> and <figcaption> used correctly; photo has meaningful alt text using user's name
- Skills: Each category group is wrapped in a <div role="group" aria-labelledby="[category-heading-id]">
- All new CSS uses the existing CSS variables — no hardcoded color values
- All new classes follow a consistent BEM-like naming: .about__photo, .about__bio, .skills__grid, .skills__chip, etc.

OUTPUT FORMAT:
1. index.html — show only the #about and #skills section HTML to insert
2. style.css — show only the new CSS rules to append
3. No JS changes needed for this prompt — confirm this explicitly

Do not truncate. Output every line.
```

### ✅ After this prompt — what to check

- Scroll to the About section — you should see your photo in a blob shape beside your bio
- If your photo isn't showing, make sure `photo.jpg` (or whatever you named it) is in the same folder as `index.html`
- Scroll to Skills — you should see your skills grouped by category with pill-shaped chips
- Hover over a chip — it should slightly grow
- Toggle dark mode — all chips and text should adjust colors correctly

---

## Prompt 4 — Projects Section with Flip Cards & Modal

### What this prompt does

Adds a **Projects section** where each project is a card. When you hover over a card, it **flips** to show GitHub and live links. Clicking "View Details" opens a **popup modal** with the full project description.

### What the AI will ask you

For **each project**, the AI will ask: title, tagline, full description, tech stack, live URL, GitHub URL, and a visual keyword. It will also ask whether you want modals or external links.

> 💡 **Tip for freshers:** If you don't have a live URL, just type "none". For the visual keyword, think of a simple image that represents the project — e.g., "to-do list app", "weather dashboard", "quiz game".

### ⬇️ Copy and paste this prompt

```
Before generating anything, ask the user for their project details. For each project, collect:

1. Project title
2. One-sentence tagline (shown on the card front)
3. Full description (2–4 sentences, shown in modal)
4. Tech stack — comma-separated list of technologies used
5. Live URL (or type "none")
6. GitHub repo URL (or type "none")
7. A short keyword describing the project visually (e.g., "weather app", "e-commerce dashboard", "chat application") — this will be used to generate a relevant placeholder visual

Ask: "How many projects do you want to showcase?" and then ask for the above 7 fields for each project, one project at a time.

Also ask:
8. Should clicking a card open a modal overlay, or navigate to an external page? (Options: "Modal" or "External link")

Wait for all inputs, then generate.

Add a complete Projects section to the existing project.

PROJECT CARDS — FLIP BEHAVIOR:
- Cards are arranged in a responsive CSS Grid: 3 columns on desktop, 2 on tablet, 1 on mobile
- Each card is a 3D flip card:
  - FRONT face: shows a generated visual + project title + tagline
  - BACK face: shows GitHub icon + link, Live icon + link, and a "View Details" button
  - Flip is triggered on hover (desktop) using CSS perspective + rotateY(180deg)
  - On touch devices (mobile), flip is triggered on tap
  - Flip animation: 0.6s cubic-bezier ease, using backface-visibility: hidden
- The front face visual:
  - Generate a unique CSS-only illustration or SVG scene relevant to the project keyword the user provided (e.g., for "weather app" draw a sun/cloud SVG; for "chat app" draw speech bubble SVGs)
  - Do NOT reference any external image — everything must be inline CSS or SVG
  - The illustration fills the top 60% of the card front
  - Bottom 40% shows title and tagline on a clean background
- Card styling:
  - Consistent padding: --space-md
  - Subtle elevation: box-shadow 0 4px 16px rgba(0,0,0,0.10)
  - Border radius: --radius-md
  - On hover (before flip completes): slight translateY(-4px) lift
  - Cards adapt to dark mode via CSS variables

MODAL (if user chose "Modal"):
- Clicking "View Details" on the card back opens a centered modal overlay
- Overlay: full-screen semi-transparent backdrop (rgba(0,0,0,0.6)), clicking backdrop closes modal
- Modal box: max-width 640px, centered, scrollable if content overflows viewport
- Modal content:
  - Project title as <h2>
  - Full description paragraph
  - Tech stack displayed as chips (reuse .skills__chip styles from Prompt 3)
  - Links row: "Live Demo" button (if URL exists) + "View on GitHub" button (if URL exists) — each with the appropriate inline SVG icon
  - Close button (×) in the top-right corner of the modal with aria-label="Close modal"
- Modal open/close animation: fade + scale from 0.95 to 1.0
- When modal opens: focus moves to the modal; Tab is trapped inside; Escape closes it
- When modal closes: focus returns to the card that opened it

ACCESSIBILITY:
- Each card has role="article" and aria-label="[project title] project"
- "View Details" button has aria-haspopup="dialog" and aria-controls pointing to the modal id
- Modal has role="dialog", aria-modal="true", aria-labelledby pointing to the modal's <h2>
- All links have descriptive aria-label values (e.g., aria-label="View [project title] on GitHub")
- Flip cards must still be operable by keyboard (Tab to card, Enter/Space triggers flip or opens modal)

OUTPUT FORMAT:
1. index.html — the complete #projects section HTML including all card and modal markup, populated with the user's actual project data (no placeholders)
2. style.css — all new CSS to append
3. main.js — all new JS to append (flip card touch handling + modal open/close + focus trap)

Do not truncate. Output every line.
```

### ✅ After this prompt — what to check

- Scroll to the Projects section — you should see your project cards in a grid
- Hover over a card — it should flip to show GitHub/live links
- On mobile, tap the card — it should flip
- Click "View Details" — a modal popup should appear with full project info
- Press `Escape` — the modal should close
- Click the backdrop (outside the modal) — it should also close

---

## Prompt 5 — Contact Form, Footer & Final Polish

### What this prompt does

This is the **final prompt**. It adds a working contact form, a footer with social icons, and polishes the whole website with scroll animations and a "back to top" button.

### What the AI will ask you

The AI will ask how you want to receive form submissions (Resend, EmailJS, Formspree, or frontend-only), your email, and your social media links.

> 💡 **Recommendation for students:** Choose **"Formspree"** — it's the easiest to set up. Just go to [formspree.io](https://formspree.io), create a free account, and it gives you a URL to paste in. No backend code needed!

### ⬇️ Copy and paste this prompt

```
Before generating anything, ask the user:

CONTACT FORM:
1. Where should the form submit to? Options:
   a. "Resend API" — ask for their Resend API key and the destination email address
   b. "EmailJS" — ask for their EmailJS Service ID, Template ID, and Public Key
   c. "Formspree" — ask for their Formspree endpoint URL
   d. "Just show the frontend for now — I'll wire the backend later"
2. What is the email address they want to receive messages at?

FOOTER SOCIAL LINKS:
3. GitHub URL (or "none")
4. LinkedIn URL (or "none")
5. Twitter or Threads URL (or "none")
6. Resume PDF filename or URL (same as Prompt 1 — confirm or update)
7. Copyright name — usually their full name (confirm)

Wait for all inputs, then generate.

CONTACT SECTION (#contact):

Form fields:
- Name (required, type="text", minlength=2)
- Email (required, type="email")
- Subject (optional, type="text")
- Message (required, <textarea>, minrows=5, minlength=10)
- Submit button labeled "Send Message" with an inline SVG paper-plane icon

Client-side validation (runs on submit, not on every keystroke):
- Required fields show an inline error message below them if empty on submit attempt
- Email field validates format using a regex; shows "Please enter a valid email address" if invalid
- Error messages are <span role="alert"> elements so screen readers announce them immediately
- On validation pass, the submit button shows a spinner (CSS animation) while the async request is in flight
- Errors clear as soon as the user starts correcting the field (input event listener)

Form submission logic in main.js:
- Use fetch() to POST form data as JSON to the chosen endpoint
- If user chose Resend: POST to https://api.resend.com/emails with their API key in Authorization header — include a clearly commented warning: "// WARNING: Do not expose your API key in client-side code in production. Use a serverless function."
- If user chose EmailJS: use emailjs.sendForm() with their credentials
- If user chose Formspree: POST to their Formspree URL with fetch
- If user chose "frontend only": write the fetch call with a clearly commented placeholder // REPLACE WITH YOUR ENDPOINT and the full correct structure of the request body
- On success (HTTP 2xx): hide the form, show a <div class="confirmation-banner"> with a checkmark SVG and "Thanks! I'll get back to you soon." — banner slides in from the top with a CSS transition
- On error (non-2xx or network failure): show a non-dismissable error banner below the form: "Something went wrong. Please try emailing me directly at [user's email]." — email is a mailto: link

Form styling:
- Each field is wrapped in a <div class="form__group"> with a <label> above the input
- Labels use --color-text at full opacity; inputs use --color-bg with --color-text, border 1px solid --color-primary at 40%
- On :focus, input border color becomes --color-primary at full opacity with a subtle glow (box-shadow 0 0 0 3px --color-primary at 20%)
- Error state: border and label turn --color-accent (use a red/warning shade — add --color-error to the :root variables)
- Submit button: full-width on mobile, auto-width on desktop, uses --color-primary background, white text, --radius-md border radius, hover darkens by 10%
- All form elements adapt to dark mode via variables

FOOTER:
- Single row on desktop, stacked on mobile
- Left side: copyright line "© [current year] [user's name]. All rights reserved." — year is hardcoded to the current year
- Center: row of social icon links using inline SVGs:
  - GitHub (octocat-style mark)
  - LinkedIn (LinkedIn "in" mark)
  - Twitter/Threads (whichever URL the user provided — draw appropriate icon)
  - Email (envelope linking to mailto:[user's email])
  - Each icon: 24×24px, --color-text fill, hover fill becomes --color-primary, transition uses --transition-speed
  - Each <a> has aria-label="[Platform] profile" or aria-label="Email [user's name]"
  - All icons are keyboard-focusable with visible :focus-visible outline
- Right side: "Download Resume" link pointing to user's resume file, with a small inline download SVG icon, styled as a subtle text link with underline on hover

FINAL POLISH — apply these finishing touches across the whole page:
- Add scroll-reveal animation: sections fade up (translateY 20px → 0, opacity 0 → 1) as they enter the viewport. Use IntersectionObserver in main.js. Animation should only play once per section. Users with prefers-reduced-motion: reduce must see no animation (check this in CSS).
- Ensure all sections have consistent vertical rhythm: --space-xl padding top and bottom
- Add a "Back to top" button (fixed bottom-right, arrow-up SVG, visible only after scrolling 300px, smooth-scrolls to top on click, has aria-label="Back to top")
- Run a final check: confirm that all CSS custom properties used anywhere in style.css are defined in :root and [data-theme="dark"]. List any that are missing and add them.

OUTPUT FORMAT:
Provide clearly labeled final additions:
1. index.html — #contact section + <footer> HTML, populated with user's actual data
2. style.css — all new CSS to append including scroll-reveal, back-to-top, footer, form styles
3. main.js — all new JS to append: form validation, fetch submission, confirmation/error banners, scroll-reveal IntersectionObserver, back-to-top button visibility

Do not truncate any file. Output every line of every addition.
```

### ✅ After this prompt — what to check

- Scroll to the Contact section — you should see a clean form with Name, Email, Subject, Message fields
- Try submitting the form empty — you should see error messages appear under each required field
- Type an invalid email and submit — you should see "Please enter a valid email address"
- Fill everything correctly and submit — you should see a success banner
- Scroll down to the footer — you should see your social icons
- Click each social icon — it should open the correct profile in a new tab
- Scroll down 300px — a "back to top" arrow should appear in the bottom-right corner
- Click it — the page should scroll back to the top

---

## Tips for Getting the Best Results

### 🧠 Be specific with your answers
The more detail you give the AI, the better the output. Instead of saying *"I have some projects"*, say *"I have 3 projects: a weather app built with React and OpenWeather API, a to-do app with local storage, and a blog built with Node.js and MongoDB."*

### 🔁 If something looks wrong, ask for a fix in the same chat
Don't start a new chat. Just say something like: *"The hamburger menu isn't closing when I click a nav link. Can you fix just that part?"*

### 📁 Keep all files in one folder
Your folder should look like this before you start:

```
my-portfolio/
├── index.html
├── style.css
├── main.js
├── photo.jpg       ← your profile photo
└── resume.pdf      ← your resume
```

### 🌐 Test in a browser, not just a code editor
Open `index.html` directly in Chrome or Firefox. If you use VS Code, install the **Live Server** extension for automatic refresh.

### 🔧 Don't know what to put for a field?
- **Tagline:** Think of what you'd say in 10 seconds if someone asked "what do you do?" — e.g., *"I turn ideas into clean, working code."*
- **Career highlights (fresher):** Use: projects completed, courses finished, hackathons joined, open source contributions, or even strong grades in relevant subjects.
- **Visual keyword for projects:** Just describe the project in 2–3 words like "expense tracker", "recipe finder", "portfolio site".

---

## Frequently Asked Questions

**Q: Do I need to know how to code to use these prompts?**
A: Basic HTML/CSS knowledge helps, but you don't need to be an expert. The AI writes all the code — you just copy it into your files and follow the checklist after each prompt.

---

**Q: Can I use a different AI tool besides Claude?**
A: These prompts were designed for Claude, but they should work with other large language models too. Results may vary slightly.

---

**Q: What if the AI cuts off the code before finishing?**
A: Just reply with: *"You stopped before finishing. Please continue from where you left off."*

---

**Q: The AI changed code from a previous prompt — what do I do?**
A: After Prompt 2 onwards, the AI should only give you additions, not rewrite everything. If it rewrites everything, you can say: *"Please only give me the new additions to append to the existing files, not the full files again."*

---

**Q: My photo isn't showing in the About section**
A: Make sure the filename in the code exactly matches your photo file. Filenames are case-sensitive — `Photo.JPG` and `photo.jpg` are different. Put the photo in the same folder as `index.html`.

---

**Q: The contact form shows a success message but I'm not getting emails**
A: If you chose "frontend only", the form doesn't actually send emails yet — it just simulates success. To actually receive emails, sign up at [formspree.io](https://formspree.io) and re-run Prompt 5 with your Formspree URL.

---

**Q: Can I add more sections later (e.g., Education, Certifications)?**
A: Yes! After completing all 5 prompts, you can start a new message in the same chat and say: *"Add an Education section after the Skills section, with my university name, degree, graduation year, and GPA."*

---

*Happy building! 🎉 Your portfolio is the first thing recruiters see — make it count.*
