# aichaeljackson.com

Static site that wraps the AIchael Jackson HF Space in a full-viewport iframe.

- Live target: https://aichaeljackson.com/
- HF Space:    https://muoten-aichael-jackson.hf.space/
- Project:     https://github.com/muoten/SingerTranslator

## Files

- `index.html` — the iframe wrapper page

## Deploy

Any static host works. Easiest two:

### Cloudflare Pages
1. Create new project → connect this repo (or drag-drop the folder).
2. Build command: *(none)*. Build output: `/`.
3. Deploy.
4. In Cloudflare DNS for `aichaeljackson.com`:
   - Add CNAME: `aichaeljackson.com` → `<project>.pages.dev` (Cloudflare auto-handles apex)
   - Or use Cloudflare's "Custom domain" UI inside the Pages project.

### GitHub Pages
1. Push this folder to a public repo.
2. Settings → Pages → Source: `main` branch / root.
3. Add a `CNAME` file containing `aichaeljackson.com`.
4. At your registrar, create CNAME: `aichaeljackson.com` → `muoten.github.io`.

## Caveats

- iframe URL stays `aichaeljackson.com`; deep links inside the Space don't update the URL.
- Some HF Space sharing buttons may behave oddly (they target the original `*.hf.space` origin).
- Cold starts: HF ZeroGPU containers sleep when idle. First visitor sees the splash for 30-60s.
