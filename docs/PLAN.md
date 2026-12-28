# Plan: Sensotrend in i2X mini-site

Status, 28 December 2026: the page is approved and being published. Next: link to it from the company website.

## Goal

A one-page site at https://i2x.sensotrend.com/ that explains, in about a minute of reading, what i2X is, what Sensotrend does in it, and where to find out more.

- **Readers:** people who meet Sensotrend through i2X or the company website, such as project partners, healthcare organisations, vendors and funders.
- **Reference:** [myHealth@myHands](https://my-health-at-my-hands.sensotrend.com/) for the content, because both projects are ongoing. [xShare](https://xshare.sensotrend.com/) for the build and level of finish.
- **Not included:** news and results, which belong on i2X's website, links to our other project sites, a contact form, analytics or cookies.

## Decisions

| Question | Decision |
|---|---|
| Our role | Worded as in "Our role" below. Roles confirmed on 28 December 2026 |
| List of partners | Yes, all 38. The grant's communication rules ask for it (see "What the page must include") |
| Language | English only, like the other project sites |
| Technology | Plain HTML and CSS, like xShare |
| Repository | Public. This plan stays in the repository and its history |
| i2X logo | The official logo (see "i2X logo") |

## What the page must include

The EU's rules for Digital Europe projects ask partners who present a project on their website to include:

- a summary of the project
- the coordinator's contact details
- the list of participants
- the European flag and funding statement, at least as prominent as any other logo
- the project logo
- project results, once there are some (we link to i2X's website)
- the standard disclaimer

## Page content

The page itself holds the current text. Its sections:

1. **Header:** i2X logo, linked to i2xhealth.eu, and Sensotrend wordmark, linked to sensotrend.com.
2. **Hero:** what i2X does and what we do in it, in two sentences.
3. **About i2X:** the health record format, the five priority categories, and key figures. Points to i2xhealth.eu for news and results.
4. **Our role:** adapting our products, with a focus on patient summaries and laboratory results, and reporting problems.
5. **Shared guidance:** specification alignment, readiness model and testing recommendations.
6. **Why it matters to us**, with a link to sensotrend.com.
7. **Consortium:** coordinator, contact address, duration and all 38 partners by country.
8. **Footer:** the EU emblem, funding statement and disclaimer together, and a line saying that Sensotrend Oy publishes the site.

The page stands on its own and should stay correct without updates. It has no news, events or upcoming dates, and doesn't link to our other project sites.

i2X's own pages disagree on some numbers: 9 or 10 implementing countries, and 14 healthcare settings or 16 sites. We leave these out.

## Look

The page follows i2X's own website and banners:

- **Four parallel lines**, very large and cropped by the edge, as on i2X's banners. In our hero they run around Sensotrend's blue circle, which keeps the wordmark's proportions and colour (`#17458D`).
- **Four dots** before each section label.
- **Headings** that start bold and end light, in Inter.
- **Section colours:** pale blue, navy `#212B55` with white figure cards, white, and one full yellow section `#FFED00`.
- **Pill buttons** and cards with 12 px rounded corners.

## i2X logo

The page uses the official logo with tagline, unmodified. We chose the CMYK colour file because its blues are the ones on i2X's website. The RGB file is brighter and matches the project's banners.

The favicon is the official simplified logo, which the project's logo manual asks for at small sizes.

The manual says the logo must not be redrawn, adapted or recoloured, and needs clear space around it. The margins in the official files are that clear space. So we don't use a redrawn or animated logo unless UpHill approves one. The lines in our hero are a separate drawing in the project's style, not the logo.

All the logo files are in `brand/i2x/`, outside the published site.

## Build

```
site/                  the only published folder
  index.html
  styles.css
  assets/              logos, hero.svg, share.png, favicon, EU emblem, Inter font and licence
brand/i2x/             official i2X logos, not published
docs/PLAN.md           this plan
.github/workflows/     publishes site/ to GitHub Pages
README.md              purpose, preview, publishing, asset sources
```

- No JavaScript, no build step, and no requests to other servers. The same strict content security policy as xShare.
- Publishing only `site/` keeps this plan off the website. xShare publishes its whole repository instead.
- Accessibility target is WCAG 2.2 AA, including increased contrast, forced colours and reflow at 320 px.

## Steps

1. **Agree** on the wording. Done.
2. **Build** the page and the hero illustration. Done.
3. **Check** facts and links, accessibility (automated and keyboard), phone and desktop layouts, and the share image. Done.
4. **Approve** the final text. Done.
5. **Publish:** make the repository public, turn on GitHub Pages with the custom domain, and enforce HTTPS. Approved on 28 December 2026.
6. **Link** to the site from the Projects page of the company website, in English and Finnish. Ask i2X to link to it if they wish.
7. **Update this plan** to cover maintaining the site instead of building it.

## Publishing notes

- The DNS record for `i2x.sensotrend.com` already points to `sensotrend.github.io`.
- The repository is public from launch.

## After launch

We don't plan regular updates. Change the page only if our role or the list of partners changes, and when the project ends in 2029.
