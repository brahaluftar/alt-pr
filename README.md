# ALT – alt-pr.com

Static one-page site for https://alt-pr.com/ (redesign, 2026). The animated pixel
background `assets/images/bg.gif` from the original site is kept.

- `index.html` – the whole page (HTML, CSS and JS inline, no build step).
- `assets/images/logo-light.svg` – the ALT logo with light grey text for the dark background
  (`image03.svg` is the original logo).
- Languages: Albanian (default) and English. Albanian text is in the HTML; each translated element
  has `data-i18n="key"` (attributes: `data-i18n-alt`, `data-i18n-aria-label`, `data-i18n-content`) and
  its English text is in the `EN` object in the script. The switcher (SQ | EN) remembers the choice;
  `?lang=en` opens the English version directly. To change a text, edit both the HTML (sq) and `EN`.
- The contact form opens the visitor's e-mail program; the address is `CONTACT_EMAIL` in the
  script at the end of `index.html`.

Serve locally:

```bash
python3 -m http.server 8000
```
