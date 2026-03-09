# MintDocs – Documentation-Style Marketing Page

This project recreates a **desktop-first documentation-style marketing page** inspired by the [Mintlify homepage](https://www.mintlify.com/). It focuses on **content structure, readability, and layout accuracy** rather than interactivity or responsiveness.

The implementation uses **only HTML and CSS** — no JavaScript, no TailwindCSS, and no animation effects.

---

## Sections Implemented

- **Top Navigation Bar**
  - Logo mark + logotype
  - Primary navigation links (`Product`, `Docs`, `Customers`, `Pricing`, `Resources`)
  - Right-aligned actions: `Sign in` and primary CTA button (`Start for free`)

- **Hero Section**
  - Eyebrow label: “The intelligent knowledge platform”
  - Main headline and supporting copy
  - Email-style input with primary CTA button (`Start now`)
  - Large illustration block combining:
    - A docs-style window (sidebar + content)
    - A compact assistant/chat window overlapping the main card

- **Documentation Preview Section**
  - Left-hand **static sidebar navigation** with grouped sections:
    - Getting started
    - Customize
    - Advanced
  - Right-hand main content with:
    - Section pill (`Docs preview`)
    - Heading + subtitle
    - Three documentation “feature” cards laid out in a 3-column grid

- **Trusted By / Logos**
  - Label: “Trusted by teams building the future”
  - Row of logo-style pills for companies such as Anthropic, Coinbase, HubSpot, Zapier, Vercel, Replit

- **Feature Highlights**
  - Two-column layout:
    - Left: copy describing “Built for the intelligence age”
    - Right: UI-style preview card with a small sidebar and content area including tags like `LLMs.txt`, `MCP`, and `Search`

- **Intelligent Assistant / UI Preview**
  - Two-column layout:
    - Left: text explaining the assistant capabilities
    - Right: a large UI mockup card with:
      - Tabs/top bar
      - Document column (headings, lines, cards)
      - Chat column (messages + input)

- **Enterprise Features Section**
  - Intro block with section pill (`Enterprise-reinvention`), heading, and subtitle
  - 4-column grid of feature cards:
    - Security & access control
    - Compliance
    - Migration & partnership
    - Scale with confidence

- **Case Studies / Customer Stories**
  - Section heading (`Customer stories`) with supporting text
  - 4-column card layout with:
    - Gradient “image” headers
    - Customer label (e.g., Perplexity, X, Cognition, Vercel)
    - Headline and short description

- **Final Call-To-Action**
  - Strong heading and supporting line
  - Two CTA buttons:
    - `Get started for free` (primary)
    - `Get a demo` (secondary)

- **Footer**
  - Brand block with logo and short description
  - Multi-column link layout:
    - Explore
    - Resources
    - Documentation
    - Company
    - Legal
  - Bottom row with copyright and “All systems normal” status text

---

## Files

- `index.html` – Main HTML document with all sections.
- `styles.css` – All layout, color, and typography styles.
- `README.md` – This documentation.
- `assets/ASSETS.md` – **Brand assets**: links to [Brandfetch (mintlify.com)](https://brandfetch.com/mintlify.com), official Mintlify logo URLs used on the page, and optional local fallback.

There is **no JavaScript** and no build pipeline; everything runs as static files.

---

## Fonts & Typography

The site uses a **system-based sans-serif stack** that closely matches Mintlify’s clean UI typography:

```css
font-family: system-ui, -apple-system, BlinkMacSystemFont, "SF Pro Text",
  "Inter", -apple-system, sans-serif;
```

- **Base font size**: ~15px body text for readability.
- **Headings**:
  - Hero H1: ~40px, tight tracking (documentation-style hero).
  - Section headings: 22–24px with slight negative letter-spacing.
- **Labels / Pills**:
  - Uppercase, small caps with increased letter-spacing to echo Mintlify’s pills and section tags.

---

## Colors

Colors are defined as CSS custom properties in `styles.css` under the `:root` selector. They approximate the dark, gradient-heavy Mintlify aesthetic:

- **Backgrounds**
  - `--bg-body: #020617;` – Deep navy/dark slate body background.
  - `--bg-hero-gradient` – Stacked radial gradients using teal and blue to mimic Mintlify’s hero glow.
  - Section and card backgrounds use combinations of:
    - `rgba(15, 23, 42, 1)` (near-black slate)
    - Radial highlights with cyan, teal, and neutral gray.

- **Text**
  - `--text-strong: #f9fafb;` – High contrast headings.
  - `--text-primary: #e5e7eb;` – Main body text.
  - `--text-muted: #9ca3af;` – Secondary copy.
  - `--text-soft: #6b7280;` – Labels, pills, and meta text.

- **Accent & Logo**
  - `--accent: #38bdf8;` and `--accent-strong: #0ea5e9;` – Primary cyan accent used in gradients and details.
  - Logo mark gradient:
    - `--logo-mark-start: #22c55e;` (green)
    - `--logo-mark-end: #38bdf8;` (cyan)
  - Primary CTA buttons use a **green → cyan** gradient similar to Mintlify’s hero buttons.

- **Borders & Depth**
  - `--border-subtle` and `--border-strong` use semi-opaque slate/gray tones.
  - Cards and navigation use soft box-shadows (`--shadow-soft`, `--shadow-subtle`) to create a layered documentation feel.

---

## Layout & Structure Notes

- **Desktop-first**: The page is laid out for a **fixed-width desktop view** using a centered `.container` at **1120px**. No responsive breakpoints are required or included.
- **Primary grid patterns**:
  - Hero: 2-column grid (copy + illustration).
  - Docs preview: sidebar (fixed 260px) + main content.
  - Logos: inline row of logo pills.
  - Feature, Assistant, Enterprise: 2-column or 4-column grids for structured reading.
  - Case studies: 4-column card grid.
  - Footer: multi-column link grid to mirror Mintlify’s footer density.
- **No animations**: All transitions, animations, and hover effects are minimal and static (only subtle color shifts on hover for links and CTAs).

---

## Running the Project Locally

1. **Clone or download** this folder onto your machine.
2. Open `index.html` directly in a browser:
   - e.g., double-click the file, or
   - right-click and choose “Open With” → your browser.

Because there is no JavaScript and no build step, you do **not** need Node, a bundler, or any dev server to view the page.

---

## Creating a Public GitHub Repository

You can use this folder as the basis for your public GitHub repo:

1. In this project directory, initialize Git:

   ```bash
   git init
   git add .
   git commit -m "Initial MintDocs layout"
   ```

2. Create a new **public** repository on GitHub (e.g. `mintdocs-landing`).
3. Add the GitHub remote and push:

   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

Replace `<your-username>` and `<your-repo>` with your actual GitHub username and repository name.

---

## Optional: Hosting for Easy Evaluation

You can host the static site using any static hosting provider. Two simple options:

- **GitHub Pages**
  1. Push this repo to GitHub as described above.
  2. In the repo settings, enable **GitHub Pages**:
     - Source: `Deploy from a branch`
     - Branch: `main` (or `master`), folder `/root`.
  3. GitHub will give you a public URL like:
     - `https://<your-username>.github.io/<your-repo>/`

- **Netlify / Vercel**
  - Connect your GitHub repo.
  - Use `index.html` as the entry point.
  - No build command is required; just deploy as a static site.

---

## Screenshots (Recommended)

For your assignment submission, it’s recommended to include **screenshots of the final output**:

1. Run the page locally in your browser.
2. Take full-width desktop screenshots (e.g. PNG files).
3. Save them in a `screenshots/` folder at the project root and mention them here, for example:
   - `screenshots/home-full.png`
   - `screenshots/docs-preview.png`

You can then reference these images directly in this README or in your assignment submission.

---

## Evaluation Checklist Mapping

- **Structural accuracy compared to the reference site**
  - All major sections from the prompt are present and ordered to mirror Mintlify’s homepage.

- **Content layout and readability**
  - Fixed-width centered layout, careful spacing, and typographic hierarchy for headings, body text, and labels.

- **Sidebar and main content alignment**
  - The documentation preview section uses a 2-column grid with a left sidebar and right main content, closely resembling a real docs layout.

- **Font, spacing, and color consistency**
  - A single system sans-serif stack, consistent line heights, and color tokens ensure a cohesive visual system across sections.

- **Overall fidelity to the original design**
  - Dark gradient background, pill labels, logo pills, card-based layouts, and assistant-style UI mockups all echo the Mintlify aesthetic while remaining fully static and HTML/CSS-only.

