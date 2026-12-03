# PA1 — Styled Website · <Your Name> (@<your-github-username>)

CSDP 232 · Internet Programming · Fall 2026

## About this site

- Site I styled: <!-- write "my own HTML site" or "the supplied Hawk Study Spots site" -->
- Pages: <!-- list every .html file -->
- How to view: download or clone this repository and open `index.html` in a browser.

## Color and contrast check

| Text | Text color | Background color | Contrast ratio (from DevTools) |
|---|---|---|---|
| Body text | | | |
| Link text | | | |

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
<!-- Describe what your screenshot shows. The image file is screenshots/devtools-cascade.png -->

![DevTools Styles pane showing a crossed-out declaration](screenshots/devtools-cascade.png)

## Validation

<!-- Paste the CSS validator result into screenshots/css-validation.png.
     Write one sentence: how many errors did the validator report for your final CSS? -->

![W3C CSS Validator result](screenshots/css-validation.png)

## AI use statement

I used Claude to double check my work and learn the proper coding assets.
