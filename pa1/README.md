# PA1 — Styled Website · Valentino (@gaigtino-glitch)

CSDP 232 · Internet Programming · Fall 2026

## About this site

- Site I styled: the supplied Hawk Study Spots site
- Pages: index.html, spots.html, tips.html
- How to view: download or clone this repository and open `index.html` in a browser.

## Color and contrast check

| Text | Text color | Background color | Contrast ratio (from DevTools) |
|---|---|---|---|
| Body text | #000000 | #ffffff | 21:1 |
| Link text | #2e5584 | #ffffff | 7.6:1 |

## Cascade log

Answer in your own words. Point to real rules in your `css/style.css`.

### 1. Two rules, one element

The `<h1>` inside `<header>` is targeted by two rules that both set the `color` property.

`header` — specificity (0, 0, 1) — sets `color: #e8eef6`

`header h1` — specificity (0, 0, 2) — sets `color: #ffffff`

`header h1` wins. It has a higher specificity score because it names two elements instead of one. It also directly targets the `<h1>`, while `header` only sets the color on the parent and lets it trickle down. Direct rules always beat inherited ones, so the `<h1>` shows up white instead of light blue.

### 2. Inheritance

**Inherited property:** `color`

The `<p>` inside `<header>` inherits `color: #e8eef6` from the `header` rule. `color` is an inherited property, so it flows down from parent to child automatically. You can tell because there is no rule directly targeting `header p` for color. It just picks it up from the parent.

**Non-inherited property:** `padding`

`header` has `padding: 16px`, but that padding does not pass down to the `<h1>` or `<p>` inside it. You can tell because if you check the `<h1>` in DevTools, it shows no padding coming from the header. Layout properties like padding and margin stop at the element they are set on.

### 3. DevTools evidence

The screenshot shows the Styles pane in DevTools with the `<h1>` inside `<header>` selected. You can see two color rules listed. The `header` rule is crossed out, which means the browser recognized it but did not apply it. Right below it, the `header h1` rule shows `color: #ffffff` with no strikethrough, which is the one actually being used. The crossed-out line is DevTools showing you exactly where the cascade made its decision.

![DevTools Styles pane showing a crossed-out declaration](screenshots/devtools-cascade.png)

## Validation

The W3C CSS Validator reported zero errors for my final style.css.

![W3C CSS Validator result](screenshots/screenshot-cssValid.png)

## AI use statement

I used Claude to double check my work and learn the proper coding assets.
