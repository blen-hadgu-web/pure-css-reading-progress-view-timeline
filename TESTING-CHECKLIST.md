# Testing & Quality Assurance Checklist

**Project:** Pure CSS Reading Progress & View-Timeline Content  
**Lab:** Week 07 Lab — Pure CSS Scroll Progress & Reveals  
**Author:** Blen Hadgu  

---

## 1. The Reading Progress Indicator Verification

- [ ] `.progress-indicator` is fixed at the top of the viewport (`z-index: 1000`).
- [ ] At scroll position 0px (top of page), the progress bar is at `scaleX(0)`.
- [ ] As the user scrolls down the article, the progress bar smoothly expands horizontally in direct proportion to scroll depth.
- [ ] At the bottom of the page, the progress bar reaches `scaleX(1)` (100% width).
- [ ] **Compositor Acceleration:** Verify in DevTools that `animation-timeline: scroll(root)` runs on the GPU compositor thread.

## 2. Individual Card Reveal Check (`view()`)

- [ ] Each `.reveal-card` element starts with `opacity: 0` and `translateY(40px)` when below the fold.
- [ ] As each card enters the viewport threshold (`entry 10% cover 35%`), it smoothly scales to `1.0` and fades to full opacity.
- [ ] **Independent Tracking:** Verify that the 4 cards do NOT all pop in simultaneously; each card tracks its own position and reveals independently.
- [ ] Hovering over any card triggers a subtle, smooth elevation micro-interaction (`translateY(-0.35rem)`) and icon rotation.
- [ ] **Zero JavaScript:** Verify that no scroll event listeners or IntersectionObserver scripts are running.

## 3. Hardware Performance & Paint Flashing Audit

- [ ] Open Chrome DevTools > More tools > **Rendering**.
- [ ] Check **Paint flashing**.
- [ ] Scroll down the page and hover over cards.
- [ ] Verify that scrolling does NOT cause full-screen green paint rectangles—all motion runs on the compositor thread.

## 4. Reduced-Motion Accessibility (`prefers-reduced-motion`)

- [ ] Enable OS-level "Reduce Motion".
- [ ] Refresh the page:
  - All scroll animations and transitions are immediately disabled (`duration: 0s !important`).
  - The top scroll progress indicator is cleanly hidden (`display: none !important`).
  - All cards remain 100% visible, accessible, and static.

## 5. Deployment & Submission Verification

- [ ] GitHub repository visibility is set to **Public**.
- [ ] GitHub Pages deploys from `main` branch and `/(root)` directory.
- [ ] Live URL loads cleanly in an Incognito / Private browsing window.
