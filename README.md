# Pure CSS Reading Progress & View-Timeline Content

An interactive editorial article portal featuring 100% native, hardware-accelerated **CSS Scroll-Driven Animations**: a top reading progress tracker bound to `scroll(root)` and scroll-reveal content cards bound to `view()`.

This project eliminates heavy JavaScript scroll listeners and runtime frame drops by offloading all mathematical scroll calculations directly to the browser's GPU compositor thread.

## Live Website

`https://blen-hadgu-web.github.io/pure-css-reading-progress-view-timelines/`

## Public Repository

`https://github.com/blen-hadgu-web/pure-css-reading-progress-view-timelines`

## Project Structure

```text
pure-css-reading-progress-view-timelines/
├── .nojekyll
├── favicon.svg
├── index.html
├── styles.css
├── README.md
└── TESTING-CHECKLIST.md
```

## Run Locally

No package manager, build command, CSS preprocessor, or JavaScript library is required.

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Alternatively, launch with VS Code Live Server.

---

## Technical Architecture & Blueprint

### Phase 1 & 2: Style and Bind the Reading Progress Bar

A fixed top progress indicator (`.progress-indicator`) scales from `scaleX(0)` to `scaleX(1)` with `transform-origin: left` bound directly to the root scroll timeline:

```css
.progress-indicator {
  position: fixed;
  inset-block-start: 0;
  inset-inline-start: 0;
  inline-size: 100%;
  block-size: 0.35rem;
  background: linear-gradient(
    90deg,
    var(--color-primary),
    var(--color-secondary),
    var(--color-accent)
  );
  transform-origin: left;
  transform: scaleX(0);
  z-index: 1000;
  pointer-events: none;
}

@supports (animation-timeline: scroll()) {
  .progress-indicator {
    animation: scale-progress auto linear both;
    animation-timeline: scroll(root);
  }
}

@keyframes scale-progress {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```

### Phase 3: Scroll-Reveal Cards with View Timelines

Each `.reveal-card` element within `.reveal-grid` binds to its own view progress timeline (`animation-timeline: view()`) with specific range boundaries (`entry 10% cover 35%`), gracefully sliding and fading in as it crosses the viewport:

```css
@keyframes reveal-card {
  from {
    opacity: 0;
    transform: translateY(40px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@supports (animation-timeline: view()) {
  .reveal-card {
    animation: reveal-card auto linear both;
    animation-timeline: view();
    animation-range: entry 10% cover 35%;
    will-change: transform, opacity;
  }
}
```

---

## AI Tool & Prompts

**AI tool:** ChatGPT

### AI Prompt Blueprint

> "I need to write a modern CSS stylesheet for this article page [paste HTML]. The `.progress-indicator` must stay fixed at the top of the viewport. Write a CSS scroll-driven animation that scales this bar's `scaleX()` value from 0 to 1 based on the document's total scroll depth using `animation-timeline: scroll(root)`. Next, I want each `.reveal-card` inside the grid to fade in and slide up from `translateY(40px)` as it scrolls into the browser's view. Use `animation-timeline: view()` with specific view-timeline-range boundaries to choreograph the entrance threshold. Do not use any JavaScript, and ensure all animations degrade cleanly if a user has enabled 'Reduce Motion' settings on their operating system."

---

## Technical Audit & Verification

1. **Hardware Performance Test:**
   - Chrome DevTools > Rendering panel > Paint flashing: verified zero full-page repaints during scrolling.
   - Transitions strictly leverage GPU-composited properties (`transform` and `opacity`).
2. **Individual Reveal Check:**
   - Cards do not reveal in a batch; each `.reveal-card` independently tracks its own view timeline as it scrolls past the threshold.
3. **Accessibility Audit:**
   - `prefers-reduced-motion: reduce` shuts off animations cleanly (`duration: 0s !important`) and hides the progress indicator.

---

## Testing

- Test checklist: [`TESTING-CHECKLIST.md`](TESTING-CHECKLIST.md)

---

## Author

**Blen Hadgu**  
GitHub ID: `blenhadgu`  
GitHub Organization: `blen-hadgu-web`
