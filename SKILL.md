---
name: "premium-interactions"
description: "Build UI animations and distinctive navigation menus that feel premium, not AI-made. Use for micro-interactions, menu or drawer animation, drag lists, toasts, carousels, morphing nav, or \"make it feel expensive\"."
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

- **Animate `transform` and `opacity`.** Use `clip-path` when a shape must grow. Small blurs are fine on short text and icons, but slow on large areas. Animating width, height or position causes stutter.
- **Timing.** Feedback 100 to 200 ms, small movements 200 to 300 ms, full menus 350 to 600 ms. Closing is faster than opening.
- **Easing.** Ease-out for entering. A small spring for things the user touched. Not linear, except for colour or progress.
- **Answer the tap at once.** For low-risk actions such as votes and likes, show the result immediately and confirm with the server after. If it fails, put it back and say so. Send quick repeat taps in order. Never do this for payments.
- **Interruptible.** A new input redirects the motion from where it is. Never make users wait for it to finish.
- **Reduced motion.** Replace travel, tilt and bounce with a short fade or an instant change, and keep the information.
- **Touch.** Hover effects need a touch equivalent or must be optional. Wrap them in `@media (hover: hover)`.
- **One set of tokens** for duration and easing, so the product moves as one thing.

```css
:root { --ease-out: cubic-bezier(.2, .8, .2, 1); --fast: 160ms; --base: 260ms; --slow: 480ms; }
@media (prefers-reduced-motion: reduce) { :root { --fast: 1ms; --base: 1ms; --slow: 1ms; } }
```

Springs and loops driven by JavaScript need their own reduced-motion check.

## When not to animate

The more often something happens, the less it should move. Decide this before choosing an effect.

| How often | Motion |
|---|---|
| Hundreds of times a day: typing, shortcuts, moving through a list with the keyboard | None. The response must feel instant |
| Many times a day: opening a menu, switching tabs | Very short, or none |
| Now and then: dialogs, toasts, adding to a cart | Normal timing |
| Rarely: first run, a big success | Room for something special |

**Rules that prevent the usual faults**

- **Press feedback.** Buttons shrink to about 0.97 while pressed. Small, instant, and it works on touch.
- **Never grow from nothing.** Start at about 0.95 with a fade. Growing from zero looks like a pop-up advert.
- **Only the first tooltip waits and fades.** While someone moves along a toolbar, the next ones appear at once.
- **Match easing to the job.** Ease-out for things arriving and leaving. Ease-in-out for things already on screen that move somewhere else. Avoid ease-in, because it feels slow to start.
- **Hover the parent, move the child.** An element that moves away from the pointer loses its hover and flickers.
- **Swap in place.** When one thing replaces another, both use the same spot, so nothing around them shifts.
- **Objects travel in arcs.** For something flying across the screen, such as an item going to the cart, use different easing for sideways and up-and-down movement. Let it grow a little and lift its shadow halfway, then settle.
- **Shaky or blurry edges.** If text or an edge jumps by a pixel as the animation starts or ends, `will-change: transform` on that element often fixes it. Add it only where the fault is seen, because using it everywhere costs memory.

```css
.button { transition: scale var(--fast) var(--ease-out); }
.button:active { scale: .97; }

.popover { transform-origin: top left; transition: opacity var(--fast) var(--ease-out), scale var(--fast) var(--ease-out); }
@starting-style { .popover { opacity: 0; scale: .95; } }

@media (hover: hover) {
  .lift__face { transition: translate var(--base) var(--ease-out); }
  .lift:hover .lift__face { translate: 0 -8px; }
}
```

## Animation principles, for the signature moment

Film animators worked these out long ago. They make one special moment feel alive, and they are too much for everyday controls. Pick one or two.

| Principle | In an interface | Keep it sane |
|---|---|---|
| **Squash and stretch** | A dropped item flattens slightly as it lands, then recovers | 5 to 10%. As it gets shorter it gets wider, so it keeps its volume. Never squash text |
| **Anticipation** | A small pull back before a big move, such as a card dipping before it flies to the cart | Under 100 ms, and only on moves the user started. It must not delay the result |
| **Staging** | One thing moves while the rest stays still or dims | If two things compete, cut one |
| **Follow through** | Loose parts settle just after the main part stops: a tag, a shadow, an icon in a button | 40 to 80 ms behind, one small overshoot |
| **Secondary action** | A small extra that supports the main one, such as a tick drawing as the panel closes | If removing it loses nothing, remove it |
| **Exaggeration** | Push a rare success a little past real | Once per task at most |
| **Depth** | Shadow and scale agree about how high something is | Higher means a larger, softer shadow |

**Set the poses first.** Get the start and end states right as still screens, then let the browser fill in between. If either pose looks wrong when still, motion only hides it for a moment.

**Under 300 ms is the limit for anything people do often.** The longer times in this skill are only for full menus and rare moments.

## Micro-interactions

| Pattern | Use for | How | Watch out for |
|---|---|---|---|
| **Gliding tabs** | Switching between 2 to 5 views | One highlight element moves behind the labels to the active tab. For a livelier version, see the stretchy tab below | Re-measure on resize and font load. Keep tab roles and arrow keys |
| **Rolling numbers** | Totals, savings, live prices | Each digit column slides to its new value, with tabular figures | Announce only the final value to screen readers. Do not count up from zero on each visit. Move digits by line height, not by percent, and check that the visible number is the real one |
| **Like burst** | Likes, saves, small wins | The icon scales up with a spring, plus a few short-lived particles | Only when turning on. Remove particles after. Undo it if the request fails |
| **Pay to tick** | Payment, submit, save | Button becomes a spinner, then a tick, keeping its size | Show the tick only after the server confirms. Block double submits. Design the failure state too |
| **3D tilt** | One hero card or product | Rotate toward the pointer, 6 to 10 degrees at most, and ease back | Not on lists or cards with small controls. Device-motion tilt needs permission on some phones |
| **Grow from card** | Opening a detail page from a list | Shared element transition from the tapped card, reversed on back | Works only if the card and page share an image or title. Restore scroll position |
| **Pill alerts** | Status, incoming payment, upload progress | A small pill widens to show the message, then shrinks | Use a polite live region. Do not auto-hide errors or anything with an action |
| **Bouncy lists** | The end of a scroll area | Keep the platform's own overscroll | Do not rebuild scrolling in JavaScript: it breaks momentum and accessibility |
| **Word fade-in** | One short headline or assistant reply | Words fade in 30 to 50 ms apart | Keep the full text in the page from the start. Not for body copy, and never delay text people need |
| **Pointer glow** | One main button or card | A radial gradient follows the pointer through CSS variables | Subtle, and one per screen. Glow everywhere is a familiar AI look |

### State changes and small details

These are the touches generated interfaces usually skip. They are quiet feedback, so several can live in one product, but each control gets only one.

| Pattern | Use for | How | The detail that sells it |
|---|---|---|---|
| **Text swap** | A label that changes, such as Copy to Copied | Old text fades up with a slight blur, new text arrives from below | Hold the width so nothing beside it moves |
| **Icon swap** | Play to pause, menu to close | Cross-fade with blur and a small scale change | Both icons share the same centre. Update the accessible name |
| **Success check** | An action confirmed | The circle settles, then the tick draws | Only after the action really succeeded |
| **Checkbox check** | Forms and lists | The tick draws along its path | Keep the real checkbox underneath |
| **Confetti** | A rare milestone, such as first publish | A short burst from the button | It starts at the button and falls. Never on routine saves |
| **Gooey reveal** | A plus button that opens a few actions | Shapes stretch apart through a blur and contrast filter | Filter the shapes only, never the icons or text |
| **Avatar group** | Overlapping people | The hovered one lifts, and its neighbours lift half as much | Show names on focus and tap too |
| **Card stack** | A few photos or files | Cards fan out with a small overshoot | Fan from the bottom centre, three to five cards |
| **Error shake** | A rejected field | Three or four side movements, each smaller | Always with a written message. Once per failed attempt |
| **Input clear** | Search boxes | The words blur and fade away | The field is empty at once. Keep focus in it |
| **Skeleton reveal** | Loading content | The skeleton cross-fades into the content | Same size as the content. Skip it for loads under about 300 ms |
| **Text reveal** | One greeting or heading | Lines rise and fade in, the second just behind | Once per visit, not on every return |
| **Shimmer text** | Work in progress, such as Searching | A soft light sweeps across the words | Stop the moment work ends. Keep the text readable throughout |
| **Edge glow** | One AI or live surface | A slow, soft colour moves around the border | One per screen, with muted brand colours |
| **Menu morph** | Dropdowns | The panel grows out of its button | Set the origin to the button's corner. Arrow keys and Escape work |
| **Toast** | Saved, sent, undone | Slides in, and leaves faster than it came | Pause on hover and focus. Errors stay until dismissed |
| **Step back** | Dialogs and pickers | The page behind dims as the dialog arrives | Dim it, and skip the blur on large areas, which is slow on cheap phones. A real `<dialog>` also handles focus and Escape |
| **Masked reveal** | One new image or banner | An edge slides across and uncovers it, instead of a fade | The space is reserved from the start. Not on the largest image at page load, because it delays what people came for |
| **Arrow stretch** | One text link or button | The arrow's line extends on hover and focus | Move only the arrow, so the label stays still |

```css
.field.is-invalid { animation: shake 360ms var(--ease-out); }
@keyframes shake { 20% { transform: translateX(-6px); } 45% { transform: translateX(5px); } 70% { transform: translateX(-3px); } 88% { transform: translateX(1px); } }

/* Add pathLength="1" to the tick's <path> */
.check path { stroke-dasharray: 1; stroke-dashoffset: 1; transition: stroke-dashoffset var(--base) var(--ease-out); }
input:checked + .check path { stroke-dashoffset: 0; }

.avatars > * { transition: transform var(--base) var(--ease-out); }
.avatars > :hover { transform: translateY(-8px); }
.avatars > :hover + *, .avatars > :has(+ :hover) { transform: translateY(-4px); }

/* Step back: open with dialog.showModal() */
dialog { opacity: 0; scale: .97; transition: opacity var(--fast), scale var(--fast), display var(--fast) allow-discrete, overlay var(--fast) allow-discrete; }
dialog::backdrop { background: rgb(0 0 0 / 0); transition: background-color var(--fast), display var(--fast) allow-discrete, overlay var(--fast) allow-discrete; }
dialog[open] { opacity: 1; scale: 1; }
dialog[open]::backdrop { background: rgb(0 0 0 / .45); }
@starting-style { dialog[open] { opacity: 0; scale: .97; } dialog[open]::backdrop { background: rgb(0 0 0 / 0); } }

.unmask { animation: unmask var(--slow) var(--ease-out); }
@keyframes unmask { from { clip-path: inset(0 0 100% 0); } to { clip-path: inset(0); } }

@media (prefers-reduced-motion: reduce) { .field.is-invalid, .unmask { animation: none; } }
```

To replay the shake on a second failed attempt, remove the class when the animation ends.

### Controls that feel physical

The controls people touch most often are usually left flat. Each of these copies something from the real world: soft rubber, weight, liquid. They are small, so more than one can live in a product.

| Pattern | Use for | How | Watch out for |
|---|---|---|---|
| **Toggle squash** | On and off switches | The knob stretches while pressed, then slides across and settles | It is still a real checkbox with `role="switch"`. The state changes at once, before the movement ends |
| **Stretchy tab** | A gliding tab highlight | The front edge leaves first and the back edge catches up, so the pill stretches on the way | Both edges finish within about 300 ms, and the label is readable throughout |
| **Button to progress** | Uploads, exports, downloads | The button turns into the progress bar in the same place, then says it is done | Show real progress. If the amount is unknown, use a moving bar and no percentage. Offer Cancel for anything long |
| **Search unroll** | A search icon in a crowded bar | The icon widens into the field, and the cursor is ready in it | On wide screens, simply show the field. Stay open while there is text. Escape clears, then closes |
| **Skeleton handoff** | One main card or image | The same light that sweeps over the skeleton wipes the real content in behind it | Only when content arrives late anyway. Never hold back content that is ready |
| **Drag tilt** | Cards moved by hand | The card leans with its speed, hangs from the point it is held by, and straightens when it stops | 12 degrees at most. Offer "Move to" as well |
| **Elastic pull** | The end of a sheet or panel you built | It follows the finger less and less, then springs back | Leave page scrolling to the platform. Do not build this for ordinary lists |
| **Liquid heart** | One rare "favourite" | The outline fills from the bottom with a wave, then a few drops jump | The saved state shows at once for screen readers. For a feed of likes, use the simple burst |

```css
/* Toggle: <input type="checkbox" role="switch" class="switch" aria-label="Wi-Fi"> */
.switch { appearance: none; position: relative; width: 52px; height: 32px; border-radius: 99px; background: var(--off, #8a8a8e); transition: background var(--base); }
.switch::before { content: ""; position: absolute; inset: 3px auto 3px 3px; width: 26px; border-radius: 99px; background: #fff; transition: translate var(--base) var(--ease-out), width var(--fast) var(--ease-out); }
.switch:checked { background: var(--on, #1f8a3d); }
.switch:checked::before { translate: 20px 0; }
.switch:active::before { width: 32px; }
.switch:checked:active::before { translate: 14px 0; }

/* Tabs: set --left and --right on the pill, in pixels from each end of the bar */
.pill { position: absolute; inset-block: 3px; left: 0; right: 0; clip-path: inset(0 var(--right) 0 var(--left) round 99px); background: var(--surface-active); }
.pill { transition: --left var(--lead, 160ms) var(--ease-out), --right var(--trail, 300ms) var(--ease-out); }
.pill[data-dir="right"] { --lead: 300ms; --trail: 160ms; }
@property --left { syntax: "<length>"; inherits: false; initial-value: 0px; }
@property --right { syntax: "<length>"; inherits: false; initial-value: 0px; }

/* Search: a real field, collapsed to its icon */
.search { width: 44px; transition: width var(--base) var(--ease-out); overflow: hidden; border-radius: 99px; }
.search:focus-within, .search:has(input:not(:placeholder-shown)) { width: min(220px, 60vw); }

@media (prefers-reduced-motion: reduce) { .pill { --lead: 1ms; --trail: 1ms; } .pill[data-dir="right"] { --lead: 1ms; --trail: 1ms; } }
```

The search field changes width, which moves its neighbours. That is acceptable for one short row and nowhere else.

```js
function movePill(bar, pill, tab) {
  const left = tab.offsetLeft, right = bar.clientWidth - tab.offsetLeft - tab.offsetWidth;
  pill.dataset.dir = left > parseFloat(pill.style.getPropertyValue('--left') || 0) ? 'right' : 'left';
  pill.style.setProperty('--left', `${left}px`);
  pill.style.setProperty('--right', `${right}px`);
}

function dragTilt(card) {
  const still = matchMedia('(prefers-reduced-motion: reduce)');
  let x = 0, y = 0, angle = 0, target = 0, frame = 0, held = false;
  const step = () => {
    angle += (target - angle) * .18; target *= .82;
    card.style.transform = `translate(${x}px, ${y}px) rotate(${angle}deg)`;
    frame = held || Math.abs(angle) > .05 ? requestAnimationFrame(step) : 0;
  };
  card.style.touchAction = 'none';
  card.addEventListener('pointerdown', e => {
    const r = card.getBoundingClientRect();
    if (Math.abs(angle) < .05) card.style.transformOrigin = `${e.clientX - r.left}px ${e.clientY - r.top}px`;
    held = true; card.setPointerCapture(e.pointerId);
    if (!frame) frame = requestAnimationFrame(step);
  });
  card.addEventListener('pointermove', e => {
    if (!held) return;
    x += e.movementX; y += e.movementY;
    if (!still.matches) target = Math.max(-12, Math.min(12, target + e.movementX * .8));
  });
  for (const type of ['pointerup', 'pointercancel']) card.addEventListener(type, () => { held = false; });
}

// Elastic pull: how far to move for a pull of `distance` pixels, never more than `limit`
const elastic = (distance, limit = 90) => limit * (1 - 1 / (distance * .55 / limit + 1));
```

### Task interactions

| Pattern | Use for | How | Watch out for |
|---|---|---|---|
| **Theme reveal** | Light and dark switch | The new theme spreads in a circle from the switch | Instant change with reduced motion. Remember the choice, and apply it before first paint |
| **Connected steps** | Setup and checkout, 3 to 5 steps | The line fills, then the next step lights up, in about 220 ms | Fill only when the step is valid. Going back must work and keep the answers |
| **Live requirements** | New passwords, usernames | Each rule ticks as it is met | Prefer length to forced symbols. Announce changes politely, and show no errors before typing starts |
| **Swipe actions** | Archive or delete in a mobile list | The action is uncovered as the finger moves and stretches to fill the gap, then snaps open or shut | Offer the same action in a visible menu. Start only on a clearly sideways move, away from the screen edge |
| **Hold to confirm** | One serious action | The button fills for about 1.2 s, and letting go early cancels | Keyboard and screen reader users get a normal confirmation instead. The label says "Hold to delete" |
| **Selection toolbar** | Formatting selected text | It appears by the selection and stays on screen | Phones show their own menu there, so dock it at the bottom. Reachable by keyboard, closes with Escape |
| **Drag stack** | Moving several files | Selected items gather into one stack with a count | Always offer "Move to" as well. Put everything back if the drop fails |
| **Empty state** | The last item is cleared | The row collapses in about 200 ms, then the message rises in | Say what happened and give one next step. Offer Undo. Keep keyboard focus somewhere sensible |

Theme reveal:

```css
::view-transition-old(root), ::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
```

```js
function switchTheme(button, apply) {
  if (!document.startViewTransition || matchMedia('(prefers-reduced-motion: reduce)').matches) return apply();
  const r = button.getBoundingClientRect();
  const x = r.left + r.width / 2, y = r.top + r.height / 2;
  const radius = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y));
  document.startViewTransition(apply).ready.then(() => document.documentElement.animate(
    { clipPath: [`circle(0px at ${x}px ${y}px)`, `circle(${radius}px at ${x}px ${y}px)`] },
    { duration: 420, easing: 'ease-out', pseudoElement: '::view-transition-new(root)' }
  ));
}
```

If the site also uses "grow from card", apply that CSS only while the theme is changing.

Hold to confirm:

```css
.hold { position: relative; isolation: isolate; overflow: hidden; user-select: none; touch-action: manipulation; }
.hold::before { content: ""; position: absolute; inset: 0; z-index: -1; background: var(--danger); transform: scaleX(0); transform-origin: left; transition: transform 160ms ease-out; }
.hold.is-holding::before { transform: scaleX(1); transition: transform 1200ms linear; }
```

```js
function holdToConfirm(button, onConfirm, askInstead, ms = 1200) {
  let timer;
  const stop = () => { clearTimeout(timer); button.classList.remove('is-holding'); };
  button.addEventListener('pointerdown', e => {
    if (e.button !== 0) return;
    stop();
    button.classList.add('is-holding');
    timer = setTimeout(() => { stop(); onConfirm(); }, ms);
  });
  for (const type of ['pointerup', 'pointerleave', 'pointercancel', 'blur']) button.addEventListener(type, stop);
  // A click without a pointer comes from a keyboard or screen reader
  button.addEventListener('click', e => { if (e.detail === 0) askInstead(); });
}
```

Holding is a safeguard against slips, not a replacement for Undo. Where the action can be reversed, do it at once and offer Undo.

### Lists, stacks and carousels

Generated interfaces usually skip these: a row vanishes and the rest jump, or a new order simply appears. Show where things went.

| Pattern | Use for | How | Watch out for |
|---|---|---|---|
| **Drag lift** | Putting a list in order | The row lifts, its shadow grows, and the others move aside to show the gap | Drag from a handle, so the page still scrolls. Arrow keys on the handle do the same job. Save the order when the row is dropped |
| **Delete collapse** | Removing a row | The row fades, then the rows below slide up to close the gap | Offer Undo. Move keyboard focus to the next row, or it is lost. For the last row, see "Empty state" |
| **Avatar fan-out** | A tight group of 3 to 6 people | The faces slide apart so each can be seen | Keep the space for the open group from the start, so nothing beside it moves. Use this or the lift in "Avatar group", not both |
| **Toast stack** | Several messages at once | They sit in a pile with the newest in front, and open into a list on hover, focus or tap | Stop every timer while the pile is open. Show how many there are. Errors stay on top |
| **Carousel depth** | 3 to 7 large cards, such as albums or plans | The middle card is full size and sharp, and those at the sides are smaller and softer | It must still be a normal row people can swipe. Add previous and next buttons, and never move it by itself. Do not hide anything people need to compare |
| **Text decode** | One short heading on a technical or playful brand | Letters scramble, then settle from left to right | Under 700 ms, once per visit. Screen readers get the real words at once. It is close to a cliche, so leave it out if the brand has nothing to do with code or secrets |

One helper does the hard part of the first two. It notes where every row is, makes the change, then slides each row from its old place to its new one:

```js
const calm = matchMedia('(prefers-reduced-motion: reduce)');

function glide(list, change, skip) {
  const rows = [...list.children], before = new Map(rows.map(el => [el, el.getBoundingClientRect().top]));
  rows.forEach(el => el.getAnimations().forEach(a => a.id === 'glide' && a.cancel()));
  change();
  if (calm.matches) return;
  for (const el of list.children) {
    const gap = before.get(el) - el.getBoundingClientRect().top;
    if (gap && el !== skip) el.animate([{ transform: `translateY(${gap}px)` }, { transform: 'none' }], { id: 'glide', duration: 240, easing: 'cubic-bezier(.2, .8, .2, 1)' });
  }
}

async function removeRow(list, row) {
  const next = row.nextElementSibling ?? row.previousElementSibling;
  row.inert = true;
  next?.querySelector('button')?.focus();
  await row.animate([{ opacity: 1 }, { opacity: 0, scale: calm.matches ? 1 : .97 }], { duration: calm.matches ? 1 : 140, fill: 'forwards' }).finished;
  glide(list, () => row.remove());
}

// <ul class="order"><li><button class="handle" aria-label="Move Write the script">…</button> …</li></ul>
function reorder(list, save) {
  const gap = () => parseFloat(getComputedStyle(list).rowGap) || 0;
  list.addEventListener('pointerdown', e => {
    const handle = e.target.closest('.handle');
    if (!handle || e.button) return;
    const row = handle.closest('li');
    let start = e.clientY;
    handle.setPointerCapture(e.pointerId);
    row.classList.add('is-lifted');
    const move = e => {
      for (;;) {
        const dy = e.clientY - start, down = row.nextElementSibling, up = row.previousElementSibling;
        const other = down && dy > (down.offsetHeight + gap()) / 2 ? down : up && -dy > (up.offsetHeight + gap()) / 2 ? up : null;
        if (!other) { row.style.translate = `0 ${dy}px`; return; }
        const top = row.offsetTop;
        // Move the neighbour, not the held row, or the browser lets go of the pointer
        glide(list, () => other === down ? row.before(down) : row.after(up), row);
        start += row.offsetTop - top;
      }
    };
    handle.addEventListener('pointermove', move);
    handle.addEventListener('lostpointercapture', () => {
      handle.removeEventListener('pointermove', move);
      row.classList.remove('is-lifted'); row.style.translate = ''; save();
    }, { once: true });
  });
  list.addEventListener('keydown', e => {
    const row = e.target.closest('.handle')?.closest('li');
    const other = row && { ArrowDown: row.nextElementSibling, ArrowUp: row.previousElementSibling }[e.key];
    if (!other) return;
    e.preventDefault();
    glide(list, () => e.key === 'ArrowDown' ? row.before(other) : row.after(other));
    save();
  });
}

function decode(el) {
  const text = el.textContent, letters = text.replace(/\s/g, ''), began = performance.now();
  if (calm.matches || !letters) return;
  el.setAttribute('aria-label', text); // for headings only
  (function step(now) {
    const done = Math.max(0, (now - began) / 600) * text.length;
    if (done >= text.length) { el.textContent = text; el.removeAttribute('aria-label'); return; }
    el.textContent = [...text].map((c, i) => i < done || /\s/.test(c) ? c : letters[Math.random() * letters.length | 0]).join('');
    requestAnimationFrame(step);
  })(began);
}
```

After a keyboard move, also say the new place in a polite live region, such as "Write the script, 2 of 4". `decode` picks from the heading's own letters, so its width hardly changes. Reserve its height, because a scrambled line can still wrap differently.

```css
.order { display: grid; gap: 8px; }
.order .handle { touch-action: none; cursor: grab; }
.order li { position: relative; transition: translate var(--base) var(--ease-out), scale var(--fast) var(--ease-out), box-shadow var(--fast); }
.order .is-lifted { z-index: 1; scale: 1.03; box-shadow: 0 12px 28px rgb(0 0 0 / .18); transition: scale var(--fast) var(--ease-out), box-shadow var(--fast); }

/* Set --i on each face: 0, 1, 2 … */
.people { display: inline-flex; gap: 4px; }
.people > * { width: 44px; translate: calc(var(--i) * -30px); transition: translate var(--base) var(--ease-out); }
.people:hover > *, .people:focus-within > * { translate: 0; }

/* Newest toast has --i: 0. Every toast is the same height here */
.toasts { display: grid; align-items: end; }
.toasts > * { grid-area: 1 / 1; z-index: calc(9 - var(--i)); transform-origin: bottom; translate: 0 calc(var(--i) * -10px); scale: calc(1 - var(--i) * .05); transition: translate var(--base) var(--ease-out), scale var(--base) var(--ease-out); }
.toasts:is(:hover, :focus-within, .is-open) > * { translate: 0 calc(var(--i) * (-100% - 8px)); scale: 1; }
.toasts > ::before { content: ""; position: absolute; inset: 100% 0 auto; height: 8px; } /* no gap for the pointer to fall through */

.deck { display: flex; gap: 16px; overflow-x: auto; scroll-snap-type: x mandatory; padding-inline: calc(50% - 120px); }
.deck > * { flex: 0 0 240px; scroll-snap-align: center; }
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .deck > * { animation: depth linear both; animation-timeline: view(inline); }
    @keyframes depth { 0%, 100% { scale: .8; opacity: .5; filter: blur(4px); } 45%, 55% { scale: 1; opacity: 1; filter: none; } }
  }
}
```

Browsers without scroll-linked animation show the carousel flat, and it still works. The blur is acceptable because only two or three cards are on screen. Drop it if a cheap phone stutters.

### Two worked examples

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

## Native feel

People notice these details only when they are missing. Phones provide most of them for free, so the first job is not to break them. Rebuild one only when the platform cannot supply it.

| Detail | On the web | In a native app |
|---|---|---|
| **Smooth corners** | `corner-shape: squircle` on top of `border-radius`. Browsers without it show normal rounded corners | Use the system's continuous corner style. App icons are masked for you, so supply a square image |
| **Optical centring** | Move a play triangle right by about a tenth of its width, and judge it by eye. Same for arrows and other lopsided icons | The same. System icons are often already adjusted |
| **Forgiving keyboard** | Predicting the next key belongs to the system. Help it with the right `type`, `inputmode`, `autocomplete` and `enterkeyhint` | Set the matching keyboard and content types |
| **Easy targets** | Aim for 44 px. Extend small icons with an invisible area that does not overlap its neighbours | 44 pt on iOS, 48 dp on Android |
| **Password peek** | Use a real password field so the phone can show the last letter. Add a Show button, and allow paste and password managers | Use the secure text field, never a home-made mask |
| **Tap to top** | On iPhone this works when the page itself scrolls, not a full-height box inside it. Let the page scroll | Leave it on for one scroll view per screen |
| **Picker clicks** | Use the native date and time inputs. Vibration is not available in iPhone browsers, so never rely on it | Selection haptics, one light click per step |
| **Shake to undo** | Do not build it. Give a visible Undo | Support the system undo, and still show an Undo button |
| **Edge swipe back** | Give each screen its own history entry, so going back returns one step with the scroll position kept. Keep drawers and carousels off the left edge | Keep the system back gesture when using a custom header |
| **Undo send** | Hold the action on the server for 5 to 10 seconds with a visible Undo, then send | The same |

**Undo send is the most useful of these.** Prefer it to an "Are you sure?" box for anything that can wait a few seconds. Hold the action on the server, not in a browser timer, or closing the tab loses the message. Say "Sending" until it has really gone. Do not use it where a delay does harm, such as an emergency alert, and still confirm payments and permanent deletions first.

```css
.card { border-radius: 24px; }
@supports (corner-shape: squircle) { .card { border-radius: 32px; corner-shape: squircle; } }

.play-icon { transform: translateX(10%); }

.icon-button { position: relative; width: 28px; height: 28px; }
.icon-button::after { content: ""; position: absolute; inset: -8px; }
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