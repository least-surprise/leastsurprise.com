<!--
  SPDX-FileCopyrightText: 2026 Least Surprise Oy
  SPDX-License-Identifier: MIT
-->

# leastsurprise.com

Static calling card for Least Surprise. No JavaScript or build step.

## Preview

Open `site/index.html` directly or run the following from the repository root
and visit <http://localhost:8000/>:

```sh
python3 -m http.server --directory site
```

## Deployment

In **Settings → Pages**, select **GitHub Actions** as the publishing source.
The Pages workflow publishes only `site/` on pushes to `main` or manual runs.

Configure `leastsurprise.com` as the custom domain in Pages settings, point
DNS to GitHub Pages, and enable **Enforce HTTPS** once the certificate is ready.
