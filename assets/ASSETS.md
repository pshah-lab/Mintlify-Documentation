# Brand assets

This page uses Mintlify brand assets from official and third-party sources.

## Brandfetch (mintlify.com)

- **Brand page**: [brandfetch.com/mintlify.com](https://brandfetch.com/mintlify.com)  
  Use this page to view and download logos, colors, and other brand assets in one place.

- **Brandfetch Logo API** (requires free API key):  
  [developers.brandfetch.com](https://developers.brandfetch.com)  
  Logo URLs look like: `https://cdn.brandfetch.io/mintlify.com/w/400/h/400/icon?c=YOUR_CLIENT_ID`

## Mintlify official logo (used on this site)

These are the URLs used in `index.html`. They are hosted by Mintlify and referenced from their documentation.

| Use       | URL |
|----------|-----|
| Dark logo (nav, footer, hero) | `https://mintlify.s3-us-west-1.amazonaws.com/mintlify/logo/dark.svg` |
| Light logo (for light backgrounds) | `https://mintlify.s3-us-west-1.amazonaws.com/mintlify/logo/light.svg` |

## Other sources

- **Simple Icons** (Mintlify icon): [github.com/simple-icons/simple-icons](https://github.com/simple-icons/simple-icons) (see `icons/mintlify.svg`).
- **Iconbuddy** (multiple formats): [iconbuddy.com/simple-icons/mintlify](https://iconbuddy.com/simple-icons/mintlify).

## Local fallback (optional)

To avoid depending on external URLs, you can download the SVG from the official URLs above, save them in this folder (e.g. `logo-dark.svg`, `logo-light.svg`), and update `index.html` to use relative paths like `assets/logo-dark.svg`.
