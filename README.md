# Sensotrend in i2X

A one-page site about Sensotrend's part in the [i2X project](https://i2xhealth.eu/) (2025–2029), for https://i2x.sensotrend.com/. The plan is in [docs/PLAN.md](docs/PLAN.md).

## Preview

Plain HTML and CSS, with no build step:

```sh
python3 -m http.server 8767 --directory site
```

Then open http://localhost:8767/.

## Publish

Every push to `main` publishes the `site/` folder to GitHub Pages. Nothing outside `site/` is on the website, but everything in this repository is public.

The custom domain is set in the repository's Pages settings.

## Assets

`brand/i2x/` holds the official i2X logos, which belong to the project. They are not published on the site. Follow the project's logo manual: don't redraw, recolour or stretch the logo, keep clear space around it, and use the simplified version at small sizes.

| File in `site/assets/` | Source |
|---|---|
| `i2x-logo.svg` | Official i2X logo: an exact copy of `brand/i2x/i2X_Logo_Main_Tagline_Color_CMYK.svg` |
| `eu-cofunded.svg` | European Union, with fallback fonts added |
| `sensotrend-logo.svg` | Sensotrend |
| `hero.svg`, `share.png` | Made for this site |
| `favicon.svg`, `favicon.png`, `apple-touch-icon.png` | Official i2X simplified logo (`i2X_Logo_Simplified_Color_RGB.svg`) on white |
| `fonts/inter-latin.woff2` | Inter, SIL Open Font License (`inter-OFL.txt`) |
