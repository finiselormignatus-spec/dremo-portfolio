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
5. Security work: the Introduction to Hacking certification (Great Learning), plus rows deliberately left unlisted, see below
6. About, then contact

## A note on the security section

The security section lists exactly one item: the **Introduction to Hacking** certification from **Great Learning**, recorded as a completed certification and nothing more. No hacking skills, security tooling, penetration testing or hands-on assessment work are claimed anywhere on the page, and the copy says so in plain words.

Tools and platforms, plus practice and write-ups, are still "Not listed yet". When that detail is real, add it to the matching row in `index.html` under `#security` and drop the "Not listed yet" label. Do not add a course, tool or certificate before it is actually finished.

## Deploying

Push to `main`. GitHub Pages serves the repository root, so no build or deploy action is needed.
