# First Review — QR Code Component

## Context

You asked where your Frontend Mentor "QR code component" solution could be improved. Per this project's `AGENTS.md`, I'm your Newbie-level mentor — so this review is a **guided walkthrough**, not a rewritten version of your files. For each area below, I'll point at *where* to look and give a nudge, but the fix is yours to try. The goal is that you understand *why* each change matters, not just what to type.

Files reviewed: `index.html` (18 lines), `style.css` (68 lines), against `style-guide.md`.

You've got a working card that centers on the page and uses CSS variables, flexbox, and rem units cleanly — that's a solid foundation. The improvements below are the kinds of things reviewers on Frontend Mentor tend to flag, roughly in order of how much they matter.

---

## Areas to explore

### 1. Heading hierarchy — is `<h3>` the right tag here?

**Where to look:** `index.html:14` — `<h3>Improve your front-end skills…</h3>`

**Nudge:** Headings on a web page are like chapter titles in a book. If a book opened with "Chapter 3" and there was no Chapter 1 or 2, a reader (or a screen reader) would be confused. What number heading do you think should be *first* on any page? Try changing it and see if the browser still styles it the way you want — if not, that's a CSS question, not an HTML one.

**Why it matters:** Screen readers and search engines use heading levels to build an outline of your page. Skipping levels is a real accessibility issue.

---

### 2. Alt text — does `alt="qr-code"` actually help someone who can't see the image?

**Where to look:** `index.html:13`

**Nudge:** Imagine describing this image to a friend on the phone. Would you say "qr-code"? Or would you tell them *what the QR code does* — where it takes you when you scan it? The `alt` text should give a non-sighted user the same information a sighted user gets. Look at the paragraph right below the image — that text is a big hint about what the QR code is *for*.

**Why it matters:** This is the single most-common review comment on Frontend Mentor. Reviewers will spot it immediately.

---

### 3. Semantic landmarks — where does the "main content" of your page live?

**Where to look:** `index.html:10-17` — everything is inside `<body>` wrapped in generic `<div>`s.

**Nudge:** HTML has special tags that tell assistive tech "this is the main content of the page," "this is a self-contained piece of content," etc. Two tags worth researching: `<main>` and `<article>`. Which of your `<div>`s could become one of those? (Hint: you probably only need one `<main>` on the whole page.)

**Why it matters:** Screen reader users can jump straight to `<main>` — with only `<div>`s, they have to wade through everything.

---

### 4. Viewport height — `100vh` is subtly buggy on mobile

**Where to look:** `style.css:25` and `style.css:30`

**Nudge:** On phones, the browser's URL bar shows and hides as you scroll. `100vh` doesn't always account for that, so content can get cut off. Two things to research:

- `min-height` vs `height` — which one lets your content grow if it needs to?
- The newer unit `dvh` (dynamic viewport height) — what problem was it invented to solve?

Also notice you're setting height twice (once on `body`, once on `.container`). Do you need both?

**Why it matters:** This is the exact bug that makes cards "sit weirdly" on iPhone Safari.

---

### 5. Google Fonts — `@import` in CSS vs `<link>` in HTML

**Where to look:** `style.css:1`

**Nudge:** When a browser loads your page, it reads the HTML first, then starts fetching your CSS, and only *then* discovers your `@import` and fetches the font. Loading the font via `<link rel="stylesheet">` in your HTML `<head>` lets both files download in parallel. Also: your `@import` requests weights `100..900` (every weight), but `style-guide.md` says you only use **400** and **700**. What would a smaller request look like?

**Why it matters:** Faster page loads, especially on slow connections. Look up "font-display: swap" while you're there — it prevents invisible text during loading.

---

### 6. Color values — double-check against the style guide

**Where to look:** `style.css:6` — you have `--secondary-color: hsl(217, 45%, 22%)`.

**Nudge:** Compare that HSL value character-by-character against `style-guide.md`'s "Slate 900." Spot the difference? Small mismatches like this are why the design might look *almost* right but not quite.

---

### 7. Layout shift — does the QR image reserve its space before it loads?

**Where to look:** `index.html:13` — the `<img>` tag has no `width`/`height` attributes.

**Nudge:** When an image loads, if the browser doesn't know how big it will be, everything below it jumps down when it arrives. HTML `<img>` tags accept `width` and `height` attributes (in pixels) that give the browser a hint. CSS can still resize the image afterward. What's the natural size of `image-qr-code.png`?

**Why it matters:** "Cumulative Layout Shift" is one of Google's Core Web Vitals — a real performance metric, not just a nitpick.

---

### 8. Responsiveness — try resizing the browser down to 320px

**Where to look:** Nothing to point at yet — this is a test to run, not a line to change.

**Nudge:** `style-guide.md` says the design must work "from 320px to large screens." Open DevTools, set the width to 320px, and see what happens. Does the card still look good? Does anything overflow? If it works — great, you're done. If not, ask yourself: does the card *need* a media query, or would adjusting the `max-width` / `padding` be enough?

---

### 9. Small CSS cleanups (least important — save for last)

- `style.css:40` — `padding: 1.6rem 1.6rem 4rem 1.6rem` can be written with three values. Look up "CSS padding shorthand."
- `style.css:19` — `font-size: 62.5%` is a common trick to make `1rem = 10px`. It works, but some accessibility folks argue against it. Worth reading one article about the trade-off — no need to change anything, just know what you're doing.
- The universal selector `*` reset — fine as is. A more thorough version includes `*, *::before, *::after`. Not a must.

---

## How to verify your improvements

Work through the list top to bottom (they're rough-ordered by impact). After each change:

1. **Reload the page** — open `index.html` in your browser (or run `python3 -m http.server` from the repo root and visit `http://localhost:8000`). Does it still look like the design in `design/desktop-design.jpg` and `design/mobile-design.jpg`?
2. **Validate the HTML** — paste your HTML into https://validator.w3.org/#validate_by_input to catch mistakes.
3. **Check accessibility** — open Chrome DevTools → Lighthouse tab → run an "Accessibility" audit. Your score should go up as you fix items 1–3.
4. **Test responsiveness** — DevTools → toggle device toolbar → drag the width down to 320px. Nothing should overflow.
5. **Test with the keyboard** — press Tab. Nothing to focus on this page (no buttons/links), but get in the habit.

When you're done with an item, come back and tell me *what you tried* and *what happened* — I'll help you work through anything that didn't behave the way you expected. Remember: the goal isn't to check items off, it's to understand *why* each one matters.
