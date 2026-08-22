# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### Screenshot

<img width="1512" height="828" alt="image" src="https://github.com/user-attachments/assets/b796792e-93c8-4000-9bf7-80eea044057e" />

### Links

- Solution URL: https://github.com/gmansoain/responsive-qr-code-component.git
- Live Site URL: https://gon-responsive-qr-code.netlify.app/x§

## My process

### Built with

- Semantic HTML5 markup (`<main>`, single `<h1>`)
- CSS custom properties (variables)
- Flexbox
- Dynamic viewport units (`dvh`) for full-height centering
- Self-hosted web fonts via `@font-face` with `font-display: swap`
- Responsive, fluid layout (works from 320px to large screens)
- Mobile-friendly, accessibility-conscious markup

### What I learned

This challenge looked like a simple centered card, but digging into the details taught me a surprising amount about mobile quirks, web fonts, and performance. Here are the main things that clicked for me.

**1. Centering full-page — and why `100vh` misbehaves on mobile**

I originally used `height: 100vh`, but I learned that on phones the browser's URL bar shows and hides as you scroll, and `vh` resolves to the *largest* viewport (bar hidden). That makes a `100vh` box taller than the visible area when the bar is showing, so content gets cut off. The fix was the newer **dynamic viewport unit** `dvh`, which always matches the currently visible height. I also learned to use `min-height` instead of `height` so the box can grow if content ever needs more room, and to set it on a single element (the flex container) rather than duplicating it on `body` and `.container`:

```css
.container {
  min-height: 100dvh;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

The key mental separation: **flexbox is the centering mechanism**, while `min-height: 100dvh` just *gives the page something to center within* when it's otherwise empty. (I also learned `place-items: center` on a grid does the same job in one line, and that `svh`/`lvh` are the "always smallest / always largest" siblings of `dvh`.)

**2. Preventing layout shift (CLS) from the image**

My `<img>` had no dimensions, so the browser reserved zero space for it and everything below jumped down once it loaded. I learned to add `width` and `height` **attributes** in the HTML so the browser knows the shape up front, then use `height: auto` in CSS so it still scales responsively while keeping its aspect ratio:

```html
<img src="images/image-qr-code.png"
     alt="QR code linking to the Frontend Mentor website"
     width="300" height="300">
```

```css
.qr-code img {
  width: 100%;
  height: auto;
}
```

The attributes aren't about sizing the image (CSS does that) — they let the browser compute an `aspect-ratio` and reserve the right space before download, which kills the jump.

**3. Self-hosting the font instead of loading from Google**

I moved from Google's hosted `@import` to self-hosted `.woff2` files declared with `@font-face`. I learned this removes the third-party connection entirely (faster first paint, better privacy), and that the old "shared CDN cache" argument no longer applies because browsers now partition cache per site. I also learned to only ship the weights I actually use (400 and 700) and to keep `font-display: swap` so text is shown immediately in a fallback font and swapped once Outfit loads (avoiding invisible text):

```css
@font-face {
  font-family: 'Outfit';
  font-style: normal;
  font-weight: 400;
  font-display: swap;
  src: url('../fonts/outfit-v15-latin-regular.woff2') format('woff2');
}
```

Along the way I learned the Google Fonts URL syntax too: `wght@100..900` is a *range* (all weights), while `wght@400;700` requests just the two I need — and the `preconnect` tags Google suggests are pure speed hints that warm up the connection to `fonts.gstatic.com` before it's needed.

**4. Semantic HTML and accessibility basics**

I wrapped the card in `<main>` so assistive tech can jump straight to the main content, made the page start at a single `<h1>` (headings are like chapter numbers — you don't start at 3), and wrote `alt` text that describes what the QR code *does* rather than just saying "qr-code".

### Continued development

Areas I want to keep practicing in future projects:

- **Preloading fonts** with `<link rel="preload" ... crossorigin>` to shave off even more load time.
- Getting comfortable with **CSS Grid** for centering and layout, since I now know `place-items: center` is an even shorter alternative to flexbox here.
- Building a habit of **auditing with Lighthouse** (accessibility + Core Web Vitals) after every project.
- Testing responsiveness deliberately down to **320px** and with network throttling, rather than assuming it works.

### Useful resources

- [MDN: viewport units (`dvh`, `svh`, `lvh`)](https://developer.mozilla.org/en-US/docs/Web/CSS/length#viewport-percentage_lengths) - Explained exactly why `100vh` breaks on mobile and what `dvh` fixes.
- [MDN: `@font-face` / `font-display`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display) - Helped me understand FOUT vs FOIT and why `swap` is the sensible default.
- [web.dev: Optimize Cumulative Layout Shift](https://web.dev/articles/optimize-cls) - Clear explanation of why images need `width`/`height` attributes.
- [google-webfonts-helper](https://gwfh.mranftl.com/fonts) - Made downloading only the weights I needed as `.woff2` painless.

### AI Collaboration

I used **Claude** as a mentor throughout this challenge, guided by the project's `AGENTS.md` file which configures the assistant to teach rather than hand over code.

- **How I used it:** as a guided code reviewer and concept explainer. After building my first working version, I asked it to review the solution; it pointed me at specific lines and *nudged* me toward fixes instead of rewriting them. I then asked follow-up questions to understand the "why" behind each one (`dvh`, `font-display: swap`, self-hosting fonts, layout shift).
- **What worked well:** the back-and-forth Q&A format was great for genuinely understanding concepts, not just copying answers. Because it wouldn't write the code for me, I had to make each change myself and verify it in DevTools — which made it stick.
- **What to watch for:** it's easy to keep asking "how" until it does the thinking for you. Keeping myself in the loop (trying the change, checking the result) was what turned the guidance into learning.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)

## Acknowledgments

Thanks to Frontend Mentor for the challenge and starter files, and to the Claude AI mentor (configured via `AGENTS.md`) for the guided review that helped me understand the improvements rather than just apply them.
