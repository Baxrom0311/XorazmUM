# XorazmUM

Static showcase site for Khorezm: pages, imagery and audio, served as plain HTML,
CSS and JavaScript with no build step.

[![HTML](https://img.shields.io/badge/HTML-static-E34F26?logo=html5&logoColor=white)](index.html)
[![PWA](https://img.shields.io/badge/PWA-manifest%20%2B%20sw-5A0FC8)](manifest.json)
[![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)](vercel.json)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Pages

| File | What |
|---|---|
| `index.html` | Main page |
| `login.html` | Sign-in page |
| `css/style.css`, `css/icons.css` | Styles and icon set |
| `js/script.js` | Interaction |
| `sw.js` + `manifest.json` | Service worker and PWA manifest — installable, works offline |
| `audio/`, `images/`, `rasm/` | Media |
| `fayl/` | Design sources (Figma file, UI document, slides) |

## Run

```bash
python3 -m http.server 8000
```

Deployment is configured for Vercel in `vercel.json`, with `.vercelignore`
excluding the design sources from the published bundle.

## License

MIT — see [LICENSE](LICENSE).
