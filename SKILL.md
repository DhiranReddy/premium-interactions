---
name: "premium-interactions"
description: "Build UI animations and distinctive navigation menus that feel premium, not AI-made. Use for micro-interactions, menu or drawer animation, morphing nav, or \"make it feel expensive\"."
---

# Premium interactions

Motion feels expensive when it explains something: where a thing came from, what changed, or that an action worked. It feels cheap when everything moves. Choose few, and finish them properly.

## Workflow

1. **Read the product.** Note the stack, the design tokens, existing motion, and the main user action. Reuse the animation library already installed. Prefer CSS and the browser's own features over adding one.
2. **Choose.** At most one signature moment per screen, plus quiet feedback on controls. Pick one navigation pattern for the whole site. Say why each suits this product.
3. **Build** with the shared rules below.
4. **Test** on a phone-sized screen, with the keyboard, with reduced motion on, and by interrupting it: tap twice quickly, or close while opening.

If asked for options, offer two or three that fit, not the whole list.

## Shared rules

- **Animate `transform` and `opacity`.** Use `clip-path` when a shape must grow. Animating width, height or position causes stutter.
- **Timing.** Feedback 100 to 200 ms, small movements 200 to 300 ms, full menus 350 to 600 ms. Closing is faster than opening.
- **Easing.** Ease-out for entering. A small spring for things the user touched. Not linear, except for colour or progress.
- **Interruptible.** A new input redirects the motion from where it is. Never make users wait for it to finish.
- **Reduced motion.** Replace travel, tilt and bounce with a short fade or an instant change, and keep the information.
- **Touch.** Hover effects need a touch equivalent or must be optional. Wrap them in `@media (hover: hover)`.
- **One set of tokens** for duration and easing, so the product moves as one thing.

```css
:root { --ease-out: cubic-bezier(.2, .8, .2, 1); --fast: 160ms; --base: 260ms; --slow: 480ms; }
@media (prefers-reduced-motion: reduce) { :root { --fast: 1ms; --base: 1ms; --slow: 1ms; } }
```

Springs and loops driven by JavaScript need their own reduced-motion check.

## Micro-interactions

| Pattern | Use for | How | Watch out for |
|---|---|---|---|
| **Gliding tabs** | Switching between 2 to 5 views | One highlight element moves behind the labels to the active tab | Re-measure on resize and font load. Keep tab roles and arrow keys |
| **Rolling numbers** | Totals, savings, live prices | Each digit column slides to its new value, with tabular figures | Announce only the final value to screen readers. Do not count up from zero on each visit |
| **Like burst** | Likes, saves, small wins | The icon scales up with a spring, plus a few short-lived particles | Only when turning on. Remove particles after. Undo it if the request fails |
| **Pay to tick** | Payment, submit, save | Button becomes a spinner, then a tick, keeping its size | Show the tick only after the server confirms. Block double submits. Design the failure state too |
| **3D tilt** | One hero card or product | Rotate toward the pointer, 6 to 10 degrees at most, and ease back | Not on lists or cards with small controls. Device-motion tilt needs permission on some phones |
| **Grow from card** | Opening a detail page from a list | Shared element transition from the tapped card, reversed on back | Works only if the card and page share an image or title. Restore scroll position |
| **Pill alerts** | Status, incoming payment, upload progress | A small pill widens to show the message, then shrinks | Use a polite live region. Do not auto-hide errors or anything with an action |
| **Bouncy lists** | The end of a scroll area | Keep the platform's own overscroll | Do not rebuild scrolling in JavaScript: it breaks momentum and accessibility |
| **Word fade-in** | One short headline or assistant reply | Words fade in 30 to 50 ms apart | Keep the full text in the page from the start. Not for body copy, and never delay text people need |
| **Pointer glow** | One main button or card | A radial gradient follows the pointer through CSS variables | Subtle, and one per screen. Glow everywhere is a familiar AI look |

Gliding tabs, core idea:

```js
function moveHighlight(tab, highlight) {
  highlight.style.width = `${tab.offsetWidth}px`; // set once, not animated
  highlight.style.transform = `translateX(${tab.offsetLeft}px)`; // CSS transitions this
}
```

When tab widths differ a lot, animate `clip-path` on a highlighted copy of the labels instead, so the shape does not snap. Hide that copy from screen readers.

Grow from card, using the browser's View Transitions with a plain fallback:

```js
function openDetail(card, render) {
  if (!document.startViewTransition || matchMedia('(prefers-reduced-motion: reduce)').matches) return render();
  card.style.viewTransitionName = 'detail';
  document.startViewTransition(() => { card.style.viewTransitionName = ''; render(); });
  // the detail element in the new view has view-transition-name: detail
}
```

## Navigation patterns

First decide whether to hide the links at all. On desktop, sites that people use to get things done (shops, docs, dashboards) work better with visible links. Hidden, animated menus suit portfolios, brand sites and landing pages with few destinations, and small screens in general.

| Pattern | What happens | Suits |
|---|---|---|
| **Morphing menu** | The bar grows into a panel with images, and changes again for each section | Brands with strong photography and sub-sections |
| **Top morph** | A bar fixed at the top expands downward with a slight bounce | Product and startup sites |
| **Minimal top morph** | A small pill stretches into the menu | Landing pages with 3 to 6 links |
| **Bottom morph** | A bar near the thumb grows upward | Mobile-first products. Respect the safe area |
| **Layered drawer** | Panels in 2 or 3 brand colours drop in, slightly staggered | Bold brands. Keep the total under 600 ms |
| **Side drawer with push** | The page slides aside, as if the menu lay beneath | Editorial and agency sites |
| **Serif drawer** | A panel grows from the menu button, with large serif links | Fashion, hospitality, luxury. Only if the serif fits the brand |
| **Diagonal full screen** | Page and menu move on a diagonal | Studios and portfolios. The heaviest motion here, so give it a simple fallback |
| **Page drop** | The page moves down and previews of other pages appear above | Sites with 3 to 5 visual pages |
| **Push-down drawer** | The page moves down to reveal links beneath | Company sites, and a safe default |

Take the pattern, not another site's look: use the project's own type, colours and content.

**Every menu needs:**
- A real `<button>` with a visible label or accessible name, `aria-expanded` and `aria-controls`
- Real links, present in the HTML, with the current page marked by `aria-current="page"`
- Escape closes it and focus returns to the button
- For full-screen menus: focus stays inside and the page behind is `inert` and does not scroll. Keep the menu outside the inert element, or it is disabled too
- The menu scrolls if it is taller than the screen, including on a phone held sideways
- Navigation that still works if the animation fails

**When moving the whole page:** put the transform on a wrapper, not on `body`. A transformed parent changes how `position: fixed` children behave, so keep fixed items outside it. Keep the scroll position.

## Finish

Report what was added and why, what was left out on purpose, and what was tested. If it could not be seen running, say that the feel is unverified, because motion cannot be judged from code.