## 1. The page has no style at all

- Cause: the link points to `style/main.css`, the folder is `styles` (404 in Network).
- Fix: `href="styles/main.css"`.

## 2. The hero button has lost its label

- Cause: `.hero a` (0, 0, 1, 1) beats `.cta` (0, 0, 1, 0) and paints the label violet on violet.
- Fix: delete `.hero a`, which targeted no other link.

## 3. The content runs from edge to edge

- Cause: `margin: 0 auto` on `.container` without a `max-width`.
- Fix: `max-width: 1100px`.

## 4. The cards and the fields stick out on the right

- Cause: the reset lost `box-sizing: border-box`, so padding and border add to `width: 100%`.
- Fix: put `box-sizing: border-box` back in the reset.

## 5. The form card has the wrong frame

- Cause: typo `bordr`, ignored by the browser, which keeps its default fieldset border.
- Fix: `border: 1px solid #e3e4ef`.

## 6. The consent checkbox drifts away from its sentence

- Cause: `.waitlist-form input` stretches the checkbox to `width: 100%`.
- Fix: `.waitlist-form .consent input { width: auto; }`.

## 7. The keyboard focus is invisible

- Cause: `*:focus { outline: none; }` removes every focus ring.
- Fix: delete it and add a `:focus-visible` outline on links, fields and buttons.
