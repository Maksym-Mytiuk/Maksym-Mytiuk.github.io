# Maksym-Mytiuk.github.io

Landing page for my apps, served by GitHub Pages from the `master` branch.

| Path            | Source                                                                    |
| --------------- | ------------------------------------------------------------------------- |
| `/`             | `index.html` in this repo (hand written, two tiles)                       |
| `/recipemark/`  | built and pushed by the `Deploy` workflow of `Maksym-Mytiuk/recipemark`   |
| `/days-abroad/` | built and pushed by the `Deploy` workflow of `Maksym-Mytiuk/days-abroad-web` |

Each app's workflow replaces only its own folder. Do not edit those folders by hand.

`404.html` redirects deep links such as `/recipemark/recipe/123` to `/recipemark/?redirect=/recipe/123`; each app's
`index.html` restores the real URL. A new app needs adding to the `apps` list there and a tile in `index.html`.

Apps that use Firebase sign-in need `maksym-mytiuk.github.io` under Authentication → Settings → Authorized domains.
