# Menu ideas

A single-page recipe site for 6 dinners. It works for mixed tables of vegan and non-vegan eaters.

The page has:
- A sidebar and Prev/Next links to move between recipes.
- A servings control that rescales every ingredient amount.
- A "Vegan only" filter that hides meat, dairy, and egg sections.
- Click-to-cross-off for ingredients and steps.

## Recipes

1. Taco bar
2. Mac-n-cheese bar
3. Loaded baked potato bar
4. Miso ramen
5. BBQ pulled jackfruit and pork sliders
6. Sheet-pan fajitas

## View it

- Deployed: `http://docker-host-01:8080/menu-ideas/`
- Local: open `index.html` in a browser. No server and no internet are needed.

## Change a recipe

All recipe data is in the `RECIPES` list near the top of the `<script>` block in `index.html`.

Each recipe has `sections`. Each section has:

| Field | Meaning |
|---|---|
| `name` | Section title. |
| `v` | `true` if the section is vegan. `false` if it has meat, dairy, or egg. |
| `ing` | Ingredients, as `[quantity, unit, item]`. |
| `steps` | List of step strings. |
| `note` | Optional note under the section. |

Rules for ingredients:
- The quantity is for 6 servings (`BASE`). The page scales it.
- Use `""` as the unit for counted items, such as `[6, "", "large russet [potato|potatoes]"]`.
- Write `[singular|plural]` in the item text. The page picks the right word for the scaled amount.
- Do not write amounts inside step text. The page does not scale them.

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

The host's `~/.gitconfig` rewrites `https://github.com/` URLs to SSH. That SSH key has no access to this repo. The clone has a repo-local rule in `.git/config` that keeps this repo on HTTPS. Do not remove it.
