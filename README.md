# Menu ideas

A single-page recipe site for 7 dinners. It works for mixed tables of vegan and non-vegan eaters.

The page has:
- A sidebar and Prev/Next links to move between recipes.
- A servings control that rescales every ingredient amount.
- A "Vegan only" filter that hides meat, dairy, and egg sections.
- A US or Metric switch. Metric changes cups to mL, oz and lb to g, and °F, inches, and quarts in the steps.
- "Dual units": a second measure next to the main one, such as `1 cup (about 4 oz) flour` or `5 oz (about 1¼ cups) cheddar`.
  The page remembers both choices in the browser.
- Click-to-cross-off for ingredients and steps.

## Recipes

1. Taco bar
2. Mac-n-cheese bar
3. Loaded baked potato bar
4. Miso ramen
5. BBQ pulled jackfruit and pork sliders
6. Sheet-pan fajitas
7. Baked mac-n-cheese (adapted from [Alton Brown](https://altonbrown.com/recipes/baked-macaroni-and-cheese/))

## View it

- Deployed, direct: `http://docker-host-01:8080/menu-ideas/`
- Deployed, LAN: `https://home2.lamolabs.org/menu-ideas.html`
- Deployed, WAN: `https://home2.svcs.lamolabs.com/menu-ideas.html` (needs a login)
- Local: open `index.html` in a browser. No server and no internet are needed.

## Change a recipe

All recipe data is in the `RECIPES` list near the top of the `<script>` block in `index.html`.

Each recipe has an `id`, `title`, `blurb`, and `sections`. It can also have:

| Field | Meaning |
|---|---|
| `base` | Servings that the ingredient amounts are written for. Default is 6. |
| `source` | `{ text, url }`. The page shows it as a "Source" link. |

Each section has:

| Field | Meaning |
|---|---|
| `name` | Section title. |
| `v` | `true` if the section is vegan. `false` if it has meat, dairy, or egg. |
| `ing` | Ingredients, as `[quantity, unit, item]`. |
| `steps` | List of step strings. |
| `note` | Optional note under the section. |

An ingredient can have a fourth item, `{ gpc: N }`. It gives the grams in 1 cup of that ingredient.
The page uses it for Dual units, in both directions: cups to weight and weight to cups.
Example: `[1, "cup", "flour", { gpc: 120 }]`. Densities are approximate, so the page writes "about".

Rules for ingredients:
- The quantity is for the recipe's `base` servings (6 if not set). The page scales it.
- Use `null` as the quantity for items with no amount, such as "water to cover".
- Use `""` as the unit for counted items, such as `[6, "", "large russet [potato|potatoes]"]`.
- Write `[singular|plural]` in the item text. The page picks the right word for the scaled amount.
- Do not write amounts inside step text. The page does not scale them.
  Metric mode does convert `°F`, `N-inch`, `N-quart`, `N oz`, and `N cup` in steps, notes, and item names.

## Limits

- Cooking times and temperatures do not change with the portion size. Check doneness on large batches.
- I did not test the recipes. Taste and adjust salt and lime.
- Vegan guests: check the labels on BBQ sauce, buns, flour tortillas, and ramen noodles.

## Deploy

The site runs on `docker-host-01`. A lighttpd container serves the folder `/volume2/home/sam/lighttpd/www` on host port 8080.

To publish a change:

1. Edit `index.html` and commit.
2. Run `git push`.
3. On `docker-host-01`, as user `slm`, run `cd /volume2/home/sam/lighttpd/www/menu-ideas && git pull`.

`deploy/Makefile` is a copy of the Makefile that runs one level up, in `/volume2/home/sam/lighttpd/www`. That Makefile pulls every git site in that directory with `make pull`. The copy here is for reference. The host copy is the one that runs. If you change one, copy it to the other by hand.

The host's `~/.gitconfig` rewrites `https://github.com/` URLs to SSH. That SSH key has no access to this repo. The clone has a repo-local rule in `.git/config` that keeps this repo on HTTPS. Do not remove it.
