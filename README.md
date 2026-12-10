# signet.burks.tech

Static marketing page for Signet, served at https://signet.burks.tech as Cloudflare Workers static assets. No build step and no outside requests: all CSS, SVG and the one small script are inline in `public/index.html`.

## Layout

- `public/` is what gets served: `index.html`, `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `og.png`, `robots.txt`, and `_headers` (CSP and other security headers).
- `tools/og.html` is the source for `public/og.png`. It is not served.
- `wrangler.jsonc` points Workers static assets at `./public`.

## Preview locally

    npx wrangler dev

or just open `public/index.html` in a browser. (`_headers` only applies under wrangler or on Cloudflare.)

## Rebuild og.png

Screenshot `tools/og.html` at exactly 1200x630 with headless Chrome:

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars \
      --window-size=1200,630 --screenshot=public/og.png file://$PWD/tools/og.html
    sips -g pixelWidth -g pixelHeight public/og.png

## Notes

- If the inline script in `public/index.html` changes, update its `sha256-` hash in `public/_headers` (`script-src`), or the browser will block it.
- Cloudflare Web Analytics uses the manual beacon snippet at the end of `public/index.html`. The CSP allows `static.cloudflareinsights.com` and `cloudflareinsights.com` for it. Never switch to automatic injection.
