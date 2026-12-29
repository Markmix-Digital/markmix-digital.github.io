# markmix-digital.github.io

The old Markmix Digital site. It now sends every visitor straight to **[markmix-digital.vercel.app](https://markmix-digital.vercel.app)**, the current website (code: [Markmix-Digital/website](https://github.com/Markmix-Digital/website)).

- `index.html` redirects before anything else loads: a script at the top of the page, plus an instant meta refresh for browsers with scripts off. Old section links go to the matching page (`#about` → /about, `#work` → /work, `#contact` → /contact), and any `?query` is kept.
- `404.html` is the same page, so any other old address redirects too.
- While the browser moves on, the screen stays blank in the Markmix site's dark background (the notice only shows when scripts are off), and the connection to the new site starts early (`preconnect`).
- The page points search engines to the new site (`canonical`) and asks them not to list this one.

GitHub Pages can't send a server redirect, so this is the fastest it can be: the browser leaves as soon as the first bytes arrive.
