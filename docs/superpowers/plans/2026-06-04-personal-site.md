# Personal Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page personal site (`index.html` + `style.css` + a few small files), commit it, push to a fresh GitHub repo named `sidbaines.github.io`, enable Pages, and confirm the live site renders at `https://sidbaines.github.io`.

**Architecture:** Hand-written static HTML/CSS. No build step. No JavaScript. One semantic `index.html` with a header row (photo + name + tagline), a bio paragraph, a links row, and a small footer. All styling in `style.css` with light/dark themes via `prefers-color-scheme`. Soft-sage background (`#e7efe1` light, `#181d15` dark).

**Tech Stack:** HTML5, CSS3, GitHub Pages, `git`, `gh` CLI.

**Test discipline:** Static HTML has no unit tests. "Verify" steps mean: open the file(s) in a browser (or hit the live URL) and confirm specific observable conditions. Each task ends with a commit.

**Working directory:** All paths are relative to `/Users/sidbaines/Documents/Code/sidbaines.github.io`. The repo is already `git init`'d on branch `main` with the design spec committed.

**Spec:** See `docs/superpowers/specs/2026-06-04-personal-site-design.md`.

**Content placeholders.** Sid has not yet supplied photo / tagline / bio / LinkedIn URL / Scholar URL. The implementation uses clearly-marked placeholders so the page renders cleanly. A dedicated final task swaps in the real values once supplied.

---

## File Structure

| File | Responsibility |
|---|---|
| `index.html` | Page markup. Semantic HTML, no inline styles, links to `style.css` and `favicon.svg`. |
| `style.css` | All styling. Light theme + dark theme via `prefers-color-scheme`. Responsive via natural flow + one small breakpoint. |
| `404.html` | Styled "page not found" page. Reuses `style.css`. |
| `favicon.svg` | Sage-square monogram favicon. Inline SVG, ~1 KB. |
| `assets/photo.jpg` | Headshot. Supplied by Sid; placeholder SVG used until then. |
| `assets/photo-placeholder.svg` | Plain sage square with "SB" monogram. Used until real photo is supplied. |
| `README.md` | One paragraph: what the repo is, live URL, how to edit. |
| `.gitignore` | Already exists, contains `.superpowers/`. Will add common OS clutter (`.DS_Store`). |

---

## Task 1: Scaffold `index.html` with placeholder content

**Files:**
- Create: `index.html`

- [ ] **Step 1: Write the file**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/index.html` with this exact content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sid Baines</title>
  <meta name="description" content="Personal site for Sid Baines.">
  <link rel="icon" type="image/svg+xml" href="/favicon.svg">
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <main class="page">
    <header class="header">
      <img class="photo" src="/assets/photo-placeholder.svg" alt="Photo of Sid Baines" width="72" height="72">
      <div class="header-text">
        <h1 class="name">Sid Baines</h1>
        <p class="tagline">TAGLINE_PLACEHOLDER</p>
      </div>
    </header>

    <p class="bio">
      BIO_PLACEHOLDER. Two to four sentences about what you do and what you're interested in.
    </p>

    <nav class="links" aria-label="Contact and profiles">
      <a href="https://github.com/sidbaines">GitHub</a>
      <span class="sep" aria-hidden="true">·</span>
      <a href="LINKEDIN_URL_PLACEHOLDER">LinkedIn</a>
      <span class="sep" aria-hidden="true">·</span>
      <a href="SCHOLAR_URL_PLACEHOLDER">Scholar</a>
      <span class="sep" aria-hidden="true">·</span>
      <a href="mailto:sid@arcadiaimpact.org">sid@arcadiaimpact.org</a>
    </nav>

    <footer class="footer">
      <p>© 2026 Sid Baines</p>
    </footer>
  </main>
</body>
</html>
```

- [ ] **Step 2: Verify HTML is well-formed**

Run: `python3 -c "import xml.etree.ElementTree as ET; ET.parse('index.html')" 2>&1 || echo "(HTML5 isn't strict XML — only worry if there are obvious typos)"`
Expected: Either no output or an XML parse error that you can ignore — what we actually want is no typos. Open the file in a text editor and confirm tags balance.

- [ ] **Step 3: Open in a browser (no server needed)**

Run: `open /Users/sidbaines/Documents/Code/sidbaines.github.io/index.html`
Expected: Browser opens the page. It will look unstyled (no CSS or favicon yet). You should see the name "Sid Baines", the placeholder image (broken icon — fine for now), and the four links. Confirm all link text is present.

- [ ] **Step 4: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add index.html
git commit -m "Scaffold index.html with placeholder content"
```

---

## Task 2: Add the placeholder photo SVG

**Files:**
- Create: `assets/photo-placeholder.svg`

- [ ] **Step 1: Create the assets directory**

Run: `mkdir -p /Users/sidbaines/Documents/Code/sidbaines.github.io/assets`

- [ ] **Step 2: Write the SVG**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/assets/photo-placeholder.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 72 72" role="img" aria-label="Placeholder portrait">
  <rect width="72" height="72" rx="8" fill="#cdd8c0"/>
  <text x="36" y="44" text-anchor="middle" font-family="-apple-system, BlinkMacSystemFont, Helvetica, Arial, sans-serif" font-size="22" font-weight="600" fill="#3d5a31">SB</text>
</svg>
```

- [ ] **Step 3: Reload the page in the browser**

Refresh the tab from Task 1. Expected: the broken image icon is replaced by a sage-green rounded square with "SB" inside.

- [ ] **Step 4: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add assets/photo-placeholder.svg
git commit -m "Add placeholder photo SVG"
```

---

## Task 3: Add `style.css` with light-mode styling

**Files:**
- Create: `style.css`

- [ ] **Step 1: Write the file**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/style.css`:

```css
:root {
  --bg: #e7efe1;
  --text: #1f2a1c;
  --muted: #4a5a48;
  --link: #3d5a31;
  --photo-border: rgba(0, 0, 0, 0.08);
}

* {
  box-sizing: border-box;
}

html, body {
  margin: 0;
  padding: 0;
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  font-size: 16px;
  line-height: 1.55;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.page {
  max-width: 640px;
  margin: 0 auto;
  padding: 64px 24px 48px;
}

.header {
  display: flex;
  align-items: center;
  gap: 16px;
}

.photo {
  display: block;
  width: 72px;
  height: 72px;
  border-radius: 8px;
  box-shadow: inset 0 0 0 1px var(--photo-border);
}

.header-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.name {
  margin: 0;
  font-size: 22px;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.tagline {
  margin: 0;
  color: var(--muted);
  font-size: 14px;
}

.bio {
  margin: 32px 0 0;
}

.links {
  margin-top: 24px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 12px;
}

.links a {
  color: var(--link);
  text-decoration: underline;
  text-underline-offset: 2px;
}

.links a:hover {
  text-decoration-thickness: 2px;
}

.links a:focus-visible {
  outline: 2px solid var(--link);
  outline-offset: 3px;
  border-radius: 2px;
}

.sep {
  color: var(--muted);
  user-select: none;
}

.footer {
  margin-top: 48px;
  color: var(--muted);
  font-size: 13px;
}

.footer p {
  margin: 0;
}

@media (max-width: 480px) {
  .page {
    padding: 40px 20px 32px;
  }
  .header {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
}
```

- [ ] **Step 2: Reload the page**

Refresh the browser tab. Expected:
- Soft sage background (`#e7efe1`) across the page.
- Centered single column with the photo on the left and "Sid Baines" + tagline on its right.
- Bio paragraph below; links row below that with middot separators.
- Footer at the bottom in muted text.

- [ ] **Step 3: Verify mobile layout**

In the browser, open devtools and toggle responsive mode. Set width to 375px. Expected: the header stacks vertically — photo on its own row, name + tagline on the next. Padding reduces slightly.

- [ ] **Step 4: Verify focus styles**

Click in the address bar, then press Tab to move focus into the page. Expected: tabbing through the links shows a visible sage outline around each focused link.

- [ ] **Step 5: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add style.css
git commit -m "Add light-mode styling"
```

---

## Task 4: Add dark mode

**Files:**
- Modify: `style.css` (append a `@media` block)

- [ ] **Step 1: Append the dark-mode block**

Append this to the end of `/Users/sidbaines/Documents/Code/sidbaines.github.io/style.css`:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #181d15;
    --text: #e7efe1;
    --muted: #a3b09f;
    --link: #a8c994;
    --photo-border: rgba(255, 255, 255, 0.08);
  }
}
```

- [ ] **Step 2: Toggle OS dark mode and verify**

On macOS: System Settings → Appearance → Dark. Reload the browser tab. Expected: background becomes dark green-black (`#181d15`), text becomes light sage, links become a brighter sage (`#a8c994`).

If you'd rather not toggle the whole OS: in Chrome devtools, open the command palette (Cmd+Shift+P), type "rendering", choose "Show Rendering", then under "Emulate CSS media feature prefers-color-scheme" pick `dark`.

- [ ] **Step 3: Toggle back and confirm light mode still works**

Switch back to light mode (or set the emulation to `light`). Reload. Expected: sage background returns.

- [ ] **Step 4: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add style.css
git commit -m "Add dark-mode theme via prefers-color-scheme"
```

---

## Task 5: Add `favicon.svg`

**Files:**
- Create: `favicon.svg`

- [ ] **Step 1: Write the file**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/favicon.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" rx="6" fill="#3d5a31"/>
  <text x="16" y="22" text-anchor="middle" font-family="-apple-system, BlinkMacSystemFont, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#e7efe1">S</text>
</svg>
```

- [ ] **Step 2: Reload and check the browser tab**

Refresh. Expected: the browser tab icon shows a small sage-green square with a light "S".

(In some browsers the tab favicon only refreshes after a hard reload — Cmd+Shift+R.)

- [ ] **Step 3: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add favicon.svg
git commit -m "Add SVG favicon"
```

---

## Task 6: Add `404.html`

**Files:**
- Create: `404.html`

- [ ] **Step 1: Write the file**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/404.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Not found — Sid Baines</title>
  <link rel="icon" type="image/svg+xml" href="/favicon.svg">
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <main class="page">
    <h1 class="name">404</h1>
    <p class="tagline">This page doesn't exist.</p>
    <p class="bio">
      <a href="/">← Go to the homepage</a>
    </p>
  </main>
</body>
</html>
```

- [ ] **Step 2: Open the file in the browser**

Run: `open /Users/sidbaines/Documents/Code/sidbaines.github.io/404.html`
Expected: same sage background and typography as the homepage, with "404", a short subtitle, and a "Go to the homepage" link.

- [ ] **Step 3: Verify the link styling**

The link inside `.bio` will use the default link color — but `.bio` itself doesn't set link colors. That's fine; the browser will inherit `--link` only on `.links a`. The link in `.bio` will use the default browser link color (blue/purple). That's acceptable for v1 of a 404 page. If you want it to match, you'd add `.page a { color: var(--link); }` to `style.css` — leave this for later unless the contrast feels jarring.

- [ ] **Step 4: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add 404.html
git commit -m "Add styled 404 page"
```

---

## Task 7: Add `README.md` and `.DS_Store` to `.gitignore`

**Files:**
- Create: `README.md`
- Modify: `.gitignore`

- [ ] **Step 1: Write the README**

Create `/Users/sidbaines/Documents/Code/sidbaines.github.io/README.md`:

```markdown
# sidbaines.github.io

Personal landing page for Sid Baines. Live at **https://sidbaines.github.io**.

Hand-written static HTML/CSS hosted on GitHub Pages from the `main` branch. To edit, change `index.html` / `style.css` and `git push` — the site updates within a minute.
```

- [ ] **Step 2: Append `.DS_Store` to `.gitignore`**

Read `/Users/sidbaines/Documents/Code/sidbaines.github.io/.gitignore` first to see what's there. Then append:

```
.DS_Store
```

So the final file is:

```
.superpowers/
.DS_Store
```

- [ ] **Step 3: Commit**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add README.md .gitignore
git commit -m "Add README and ignore .DS_Store"
```

---

## Task 8: Full local verification pass

No new files. This task is a checklist.

- [ ] **Step 1: Hard-reload `index.html`**

Run: `open /Users/sidbaines/Documents/Code/sidbaines.github.io/index.html`
In the browser tab, Cmd+Shift+R to hard-reload.

- [ ] **Step 2: Visual check — desktop, light mode**

Confirm all of:
- Sage background fills the page
- Photo placeholder shows "SB" in a sage rounded square at the top-left of the header row
- "Sid Baines" appears large to the right of the photo, tagline below it
- Bio paragraph reads with placeholder text
- Four links in a horizontal row: GitHub, LinkedIn, Scholar, sid@arcadiaimpact.org — separated by middots
- Footer line at the bottom: "© 2026 Sid Baines" in muted text
- Browser tab shows the sage-square "S" favicon

- [ ] **Step 3: Visual check — mobile width**

Open devtools, set responsive width to 375px. Expected: header stacks vertically (photo on its own row), padding reduces, everything still readable.

- [ ] **Step 4: Visual check — dark mode**

Emulate dark mode in devtools (Cmd+Shift+P → "Rendering" → set prefers-color-scheme to `dark`). Expected: dark green-black background, light sage text, brighter sage links.

- [ ] **Step 5: 404 check**

Run: `open /Users/sidbaines/Documents/Code/sidbaines.github.io/404.html`
Expected: same styling, "404" heading, "go home" link works (will navigate to `file:///...//` — that's the local file system, not the live site; this is fine, the live site will route to `/` correctly).

- [ ] **Step 6: Link sanity**

Click each link on `index.html`. Expected:
- GitHub → goes to `https://github.com/sidbaines`
- LinkedIn / Scholar → still show the `_PLACEHOLDER` strings (expected — Sid hasn't supplied real URLs yet; these get fixed in Task 12)
- Email → opens your mail client with `sid@arcadiaimpact.org`

No commit needed for this task (no file changes).

---

## Task 9: Create the GitHub repository

**Files:** None. This task uses the `gh` CLI to create a remote repo.

- [ ] **Step 1: Confirm `gh` is authenticated**

Run: `gh auth status`
Expected: shows "Logged in to github.com as <your-username>".

If it's not authenticated, run `gh auth login` and follow the prompts (choose GitHub.com, HTTPS, login with web browser). Pause and tell Sid if any step needs his input — he'll do the browser login.

- [ ] **Step 2: Confirm GitHub username matches `sidbaines`**

Run: `gh api user --jq .login`
Expected output: `sidbaines`

If it's a different username, **stop and tell Sid** — the spec assumes `sidbaines.github.io` as the repo name. The repo name must match the username exactly for the root user-site URL to work. If the username differs, Sid needs to decide whether to update the spec to use the actual username or sign into the `sidbaines` account.

- [ ] **Step 3: Create the public repo**

Run from inside `/Users/sidbaines/Documents/Code/sidbaines.github.io`:

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
gh repo create sidbaines.github.io --public --source=. --remote=origin --description "Personal landing page"
```

Expected: prints something like `✓ Created repository sidbaines/sidbaines.github.io on GitHub` and `✓ Added remote https://github.com/sidbaines/sidbaines.github.io.git`.

If the repo already exists, **stop and ask Sid** how to proceed (use existing, rename, delete and recreate).

- [ ] **Step 4: Verify the remote is set**

Run: `git remote -v`
Expected: two lines showing `origin https://github.com/sidbaines/sidbaines.github.io.git` (fetch and push).

---

## Task 10: Push to GitHub and enable Pages

**Files:** None.

- [ ] **Step 1: Push `main`**

Run:
```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git push -u origin main
```
Expected: pushes all commits to `origin/main`.

- [ ] **Step 2: Enable Pages via the API**

Run:
```bash
gh api -X POST /repos/sidbaines/sidbaines.github.io/pages \
  -f 'source[branch]=main' \
  -f 'source[path]=/'
```

Expected: returns JSON describing the new Pages config (`status`, `url`, `html_url`). If you see `{"message":"Bad credentials"...}` or similar auth error, re-run `gh auth login`. If you see `{"message":"Pages site already exists"...}`, that's fine — it's already enabled.

- [ ] **Step 3: Wait for the first build**

Run:
```bash
sleep 30 && gh api /repos/sidbaines/sidbaines.github.io/pages/builds/latest --jq '.status, .error.message // "(no error)"'
```

Expected: prints `built` and `(no error)`. If status is `building`, wait another 30 seconds and try again. If status is `errored`, run `gh api /repos/sidbaines/sidbaines.github.io/pages/builds/latest` and read the error.

---

## Task 11: Verify the live site

**Files:** None. Verification only.

- [ ] **Step 1: Open the live URL**

Run: `open https://sidbaines.github.io`

Expected: the page renders exactly as it did locally — sage background, header, bio, links, footer, favicon.

(If you get a 404 immediately after a fresh deploy, give it another 30-60 seconds — DNS and the Pages CDN take a moment.)

- [ ] **Step 2: Verify 404 routing**

Run: `open https://sidbaines.github.io/no-such-page`

Expected: the `404.html` page renders. GitHub Pages serves it automatically for unknown paths.

- [ ] **Step 3: Verify dark mode on the live site**

In Chrome devtools on the live site, emulate `prefers-color-scheme: dark`. Expected: dark theme renders just like locally.

- [ ] **Step 4: Verify favicon**

Look at the browser tab. Expected: sage-square "S" favicon.

- [ ] **Step 5: Verify GitHub link on the live site**

Click the "GitHub" link. Expected: navigates to `https://github.com/sidbaines`.

(The LinkedIn and Scholar links still go to placeholder strings — that gets fixed in Task 12.)

---

## Task 12: Swap in real content

**Files:**
- Modify: `index.html`
- Add: `assets/photo.jpg`
- Modify: `index.html` (change `src` to `/assets/photo.jpg`)

This task is gated on Sid supplying:
- A photo file (JPEG or PNG)
- A tagline (one line)
- A bio paragraph (2-4 sentences)
- LinkedIn URL
- Google Scholar URL

If any of these are missing when you reach this task, **pause and ask Sid for them before continuing**. Don't make up content.

- [ ] **Step 1: Place the photo**

Sid will provide a path to a photo file. Copy it to `/Users/sidbaines/Documents/Code/sidbaines.github.io/assets/photo.jpg` (use `.jpg` extension; if Sid supplies a PNG, save as `photo.png` and adjust the `src` accordingly in the next step).

For a portrait-aspect headshot, also consider cropping it square — but a non-square photo will still display fine in the 72×72 rounded box (CSS won't crop; if the photo is tall, it'll squish). If non-square, add `object-fit: cover;` to `.photo` in `style.css` so it crops cleanly instead.

- [ ] **Step 2: Update `index.html`**

In `/Users/sidbaines/Documents/Code/sidbaines.github.io/index.html`, make these replacements:

| Find | Replace with |
|---|---|
| `src="/assets/photo-placeholder.svg"` | `src="/assets/photo.jpg"` (or `.png` if Sid provided PNG) |
| `TAGLINE_PLACEHOLDER` | Sid's tagline, verbatim |
| `BIO_PLACEHOLDER. Two to four sentences about what you do and what you're interested in.` | Sid's bio paragraph, verbatim |
| `LINKEDIN_URL_PLACEHOLDER` | Sid's LinkedIn URL, e.g. `https://www.linkedin.com/in/sidbaines/` |
| `SCHOLAR_URL_PLACEHOLDER` | Sid's Google Scholar URL |

- [ ] **Step 3 (conditional): Add `object-fit: cover` if photo is not square**

If the photo isn't a 1:1 aspect, edit `style.css` and find the `.photo` block. Add `object-fit: cover;`:

```css
.photo {
  display: block;
  width: 72px;
  height: 72px;
  border-radius: 8px;
  box-shadow: inset 0 0 0 1px var(--photo-border);
  object-fit: cover;
}
```

- [ ] **Step 4: Hard-reload locally and verify**

`open index.html`, Cmd+Shift+R. Expected: real photo shows in the header (rounded square, 72×72), real tagline beneath the name, real bio, real LinkedIn and Scholar links.

- [ ] **Step 5: Commit and push**

```bash
cd /Users/sidbaines/Documents/Code/sidbaines.github.io
git add index.html style.css assets/
git commit -m "Add real content: photo, tagline, bio, profile URLs"
git push
```

- [ ] **Step 6: Verify the live site updated**

Wait 30-60 seconds, then run: `open https://sidbaines.github.io`. Cmd+Shift+R if it serves a cached version. Expected: real content live.

- [ ] **Step 7: Click every link on the live site**

- GitHub → `github.com/sidbaines`
- LinkedIn → Sid's real LinkedIn
- Scholar → Sid's real Scholar profile
- Email → opens mail client with `sid@arcadiaimpact.org`

All four should resolve correctly. If any are wrong, fix `index.html` and re-push.

---

## Done

Site is live at https://sidbaines.github.io with the design from `docs/superpowers/specs/2026-06-04-personal-site-design.md`. Future edits: change a file, `git push`, wait 30-60 seconds, refresh.
