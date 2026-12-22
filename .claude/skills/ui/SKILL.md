---
name: ui
description: Design rules for Outreach screens. Use before creating or changing any page, component or style.
---

Outreach is a daily work tool. It should feel calm, dense and quick, like a good editor. It is not a landing page.

## Look

- One neutral scale and one accent colour. The accent marks the main action on the screen and nothing else.
- Define colours, spacing and radius once as CSS variables in `globals.css`. Use only those.
- One typeface, three text sizes, two weights. Numbers in tables use `tabular-nums`.
- Space on a 4px scale. Separate with space first, then a thin line. Avoid boxes inside boxes.
- Support light and dark from the same variables.

## Avoid

- Gradients, glows, glass effects, large shadows, and purple-on-white by default.
- A grid of identical cards where a table or list would do.
- Emoji as icons, decorative icons beside every heading, and badges for everything.
- Marketing words. Write "Add company", not "Unlock new opportunities".
- Animation, except a short fade for something that appears or leaves.

## Behaviour

- One main action per screen. Put it in the same place every time.
- Every list has an empty, loading and error state. The empty state says what to do next.
- Forms: visible labels, errors beside the field, typed values kept after an error.
- Works fully by keyboard, with a visible focus ring. Text contrast is at least 4.5 to 1.
- Works at 375px wide without sideways scrolling.

## Before finishing

Look at the screen at 375px and 1280px, in light and dark. Remove one thing that is not earning its place.
