# Personal landing page — design

**Owner:** Sid Baines
**Date:** 2026-06-04
**Status:** Approved, ready for implementation plan

## Goal

A single-page personal site hosted free on GitHub Pages at **https://sidbaines.github.io**. Purpose is a minimal landing page: short bio, headshot, links to GitHub, LinkedIn, Google Scholar, and email. No blog, no project list, no build step.

## Constraints

- Free hosting (GitHub Pages, root user-site repo).
- No build step, no Node/Ruby toolchain.
- Editable by hand and by Claude Code with minimal friction.
- Mobile-friendly and accessible defaults (sufficient contrast, semantic HTML, focus styles).
- Respects OS dark-mode preference.

## Architecture

A single static repo served by GitHub Pages from `main` / root.

```
sidbaines.github.io/
├── index.html        # the page
├── style.css         # all styling
├── 404.html          # styled "not found" page
├── favicon.svg       # inline-friendly SVG favicon
├── assets/
│   └── photo.jpg     # headshot (file provided by Sid)
└── README.md         # one-paragraph repo description
```

No JavaScript required. No external font requests. No analytics in v1.

## Page layout (Layout B — side-by-side)

Single column, `max-width: 640px`, horizontally centered, ~64px top margin on desktop, generous side padding on mobile.

```
┌──────────────────────────────────────────┐
│  [photo]   Sid Baines                    │
│   72x72    AI safety researcher          │  ← tagline
│                                           │
│  Short bio paragraph. Two to four         │
│  sentences. Lives directly under the     │
│  header row.                              │
│                                           │
│  GitHub · LinkedIn · Scholar · Email      │
│                                           │
│  © 2026 Sid Baines                        │
└──────────────────────────────────────────┘
```

- **Header row**: square photo (72px, `border-radius: 8px`) on the left, name + tagline stacked to its right. Stacks vertically below ~480px viewport.
- **Bio**: one `<p>`, 2-4 sentences.
- **Links row**: horizontal list of GitHub, LinkedIn, Google Scholar, email — separated by middots or spacing. Underlined for clear affordance.
- **Footer**: small line, copyright + year.

## Visual style

- **Tone**: clean & modern.
- **Typography**: system sans-serif stack — `-apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`. Name ~22px semibold, slight negative letter-spacing. Body ~16px, line-height 1.55. Tagline & footer in a muted color.
- **Color (light mode)**:
  - Background: **soft sage `#e7efe1`**
  - Body text: `#1f2a1c` (near-black, slightly green-tinted)
  - Muted text (tagline, footer): `#4a5a48`
  - Links: `#3d5a31` (darker sage), underlined with `text-underline-offset: 2px`
- **Color (dark mode)** — via `@media (prefers-color-scheme: dark)`:
  - Background: `#181d15`
  - Body text: `#e7efe1`
  - Muted text: `#a3b09f`
  - Links: `#a8c994`
- **Spacing**: ~64px top margin, ~32px between sections, ~12px gap between links.
- **Photo treatment**: rounded corners (`border-radius: 8px`), subtle 1px inset shadow to define the edge against the sage background.

## Content (to be supplied by Sid)

- `assets/photo.jpg` — headshot
- Tagline (one line)
- Bio paragraph (2-4 sentences)
- LinkedIn URL
- Google Scholar URL
- GitHub URL: `https://github.com/sidbaines`
- Email: `sid@arcadiaimpact.org`

The implementation will use clearly-marked placeholders for anything not yet supplied, so the page renders cleanly and the missing items are obvious to swap in later.

## 404 page

`404.html` — same styling, single message: "This page doesn't exist. Go home →" with a link back to `/`. GitHub Pages serves it automatically for unknown paths.

## Favicon

`favicon.svg` — small inline SVG, sage-colored square with monogram "SB" or a simple geometric mark. Referenced from `index.html` and `404.html` via `<link rel="icon" type="image/svg+xml" href="/favicon.svg">`.

## README

One paragraph: what the repo is (personal landing page), the live URL, and a one-line note on how to edit.

## Deploy workflow

1. Create a **public** GitHub repo named exactly `sidbaines.github.io` (the name must match the username for the root URL to work). Use `gh repo create` if `gh` is authenticated.
2. Initialize the local directory as a git repo, commit, push to `main`.
3. In repo Settings → Pages, set source to **Deploy from a branch**, branch `main`, folder `/ (root)`. This can be done via the GitHub UI or `gh api` calls.
4. Wait 30-60 seconds for first build. Site is live at `https://sidbaines.github.io`.

Future edits: change a file, `git push`, refresh.

## Testing / verification

Manual only — no automated test suite for a one-page static site.

- Open `index.html` directly in a browser locally (no server needed) to verify layout, content, and responsiveness.
- Use browser devtools to simulate mobile widths (375px, 768px).
- Toggle OS dark mode and confirm both themes render correctly.
- Click every link from the deployed site to confirm targets are reachable and correct.
- Visit a nonsense path (`/no-such-page`) on the live site to confirm `404.html` renders.

## Out of scope (v1)

- Custom domain
- Blog / writing section
- Project showcase
- Analytics
- Contact form
- Any JavaScript

These can be added later without restructuring the existing files.

## Open items

- Sid to supply: photo, tagline, bio text, LinkedIn URL, Scholar URL.
