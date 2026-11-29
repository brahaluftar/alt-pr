# ALT – alt-pr.com

Static one-page site for https://alt-pr.com/ (redesign, 2026). The animated pixel
background `assets/images/bg.gif` from the original site is kept.

- `index.html` – the whole page (HTML, CSS and JS inline, no build step).
- `assets/images/logo-light.svg` – the ALT logo with light grey text for the dark background
  (`image03.svg` is the original logo).
- The contact form opens the visitor's e-mail program; the address is `CONTACT_EMAIL` in the
  script at the end of `index.html`.

Serve locally:

```bash
python3 -m http.server 8000
```
