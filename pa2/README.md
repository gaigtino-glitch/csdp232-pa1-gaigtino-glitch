# PA2 — Book Swap Logic

**Name:** Valentino
**GitHub username:** gaigtino-glitch
**GitHub Pages link for pa2/:** https://gaigtino-glitch.github.io/csdp232-pa1-gaigtino-glitch/pa2/

## Self-check result

Self-check: 37 of 37 checks passed

## Bug log (Part C)

| Bug | Function | What I saw | Cause | Fix |
|---|---|---|---|---|
| C1 | welcomeMessage | ReferenceError: Name is not defined | Variable `name` was referenced as `Name` — JavaScript is case-sensitive, so it looked for a variable that doesn't exist | `Name` → `name` |
| C2 | isOnSale | Function returned `true` for every listing and mutated the listing's condition | Used `=` (assignment) instead of `===` (comparison), so the condition was always set to `"fair"` and the if-block always ran | `listing.condition = "fair"` → `listing.condition === "fair"` |
| C3 | cartSubtotal | Returned `NaN` instead of the correct total | Loop used `i <= cart.length`, so on the last iteration `cart[i]` was `undefined` and `.price` returned `NaN`, which poisoned the total | `i <= cart.length` → `i < cart.length` |
| C4 | addTax | Function returned `undefined` even though the math was correct | The result was computed and stored in `rounded`, but the function never returned it | Added `return rounded;` at the end |
| C5 | addShipping | `addShipping("30")` returned `"305"` instead of `35` | `subtotalText` is a string, so `+` concatenated instead of adding; `"30" + 5` gives `"305"` | Wrapped `subtotalText` in `Number()` before adding: `Number(subtotalText) + shipping` |

## Reflection

The Part A functions were pretty straightforward once I understood that every function has to `return` its answer — writing `describeListing` with a template literal was actually kind of satisfying to get right. Part B got more interesting with `cheapestAvailable`; keeping track of the "smallest so far" variable and making sure to skip sold listings took a little more thought. The bugs in Part C were the most educational part for me. C2 tripped me up at first because the page looked like it was working until I noticed every single book was showing as on sale — that's when I realized a single `=` in a condition doesn't throw an error, it just quietly breaks everything. C4 was sneaky too because all the math was right, the return statement just wasn't there. Overall this assignment made me a lot more careful about off-by-one errors in loops and type mismatches when form input comes in as a string.

## AI use statement

I used GitHub Copilot (Green tier) for autocomplete suggestions while writing the for...of loops in Part B. I reviewed each suggestion, adjusted the variable names to match the assignment's naming conventions, and typed the final logic myself. No AI tool generated complete functions for me.
