# FocusFlow — Website

Public marketing, support and privacy site for [FocusFlow](https://github.com/dgutierrezd/FocusFlow), the Mac menu-bar app for deep work.

🔗 **Live site:** https://dgutierrezd.github.io/focusflow-page/

## Pages

- **`index.html`** — Landing page (features overview)
- **`support.html`** — Support page with FAQ and contact info
- **`privacy.html`** — Privacy policy (required for Mac App Store submission)

## Purpose

This static site exists to satisfy Apple's Mac App Store Connect requirements for:

- **Support URL:** https://dgutierrezd.github.io/focusflow-page/support.html
- **Privacy Policy URL:** https://dgutierrezd.github.io/focusflow-page/privacy.html
- **Marketing URL:** https://dgutierrezd.github.io/focusflow-page/

## Tech

Plain HTML + CSS. No build step, no JavaScript, no dependencies. Deployed via GitHub Pages from the `main` branch root.

## Local preview

```bash
# From the repo root
python3 -m http.server 8000
# then open http://localhost:8000
```

## License

© 2026 Daniel Gutierrez. All rights reserved.
