# dremo-portfolio

Personal portfolio for **Fini Ignatius Selorm (Dremo)**, a web builder based in Accra, Ghana.

Live site: https://finiselormignatus-spec.github.io/dremo-portfolio/

## What's here

A single page, plain HTML and CSS, no framework and no build step, so it loads quickly on a slow connection and deploys straight from this repo.

```
index.html    all the content and markup
styles.css    design tokens, layout and responsive rules
script.js     sticky nav state, scroll reveal, footer year
assets/       project screenshots used in the work section
.nojekyll     tells GitHub Pages to serve the files as-is
```

## Sections

1. Hero: name, location and availability
2. Selected work: EasyData Shop and Marc Brainwav Premium Deals, plus an "Also built" list
3. What I do: websites, online stores, landing pages, launch and handover
4. How I work: four steps from first conversation to handover
5. Security work: intentionally empty placeholder, see below
6. About, then contact

## A note on the security section

The cybersecurity section is deliberately empty. It lists no courses, tools, certificates or experience until each one is actually completed, with its real name, issuer and date. The copy on the page says exactly that and invites anyone who needs the current status to ask directly.

When real detail is available, replace the three "Not listed yet" rows in `index.html` under `#security` with the verified items, and swap the `Placeholder` tag for a real one.

## Deploying

Push to `main`. GitHub Pages serves the repository root, so no build or deploy action is needed.
