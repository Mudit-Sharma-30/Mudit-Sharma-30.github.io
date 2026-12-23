# Mudit Sharma Personal Website

This is a static academic/professional website for Mudit Sharma.

## Main Files

- `index.html`: academic homepage with recent news, accepted publications, and research directions.
- `news.html`: full news archive, newest first, with dates and supporting links.
- `research-interests.html`: detailed Research Interest page for Multi-Armed Bandits, Dueling Bandits, Online Learning, Preference Learning, Nonconvex Optimization, continuous action spaces, Learning Theory, and active directions.
- `mab-game.html`: interactive Multi-Armed Bandit game that explains exploration, exploitation, reward, and regret.
- `gallery.html`: separate gallery page for conferences, research activities, travel, personal interests, and lab events.
- `cv.html`: printable CV page.
- `future-profile.html`: mirror/reference copy of the current full-profile homepage.
- `styles.css`: shared responsive layout and page styling.
- `professional-light.css`: shared light/dark academic layout, including homepage and news styles.
- `assets/web/`: web-sized WebP photos used by the pages (`-thumb` for the gallery grid, `-large` for the lightbox), plus the social preview image. Originals stay in their own folders.
- `favicon.svg`: browser tab icon.
- `script.js`: theme switching, mobile navigation, gallery filters and lightbox, collaborator dialogs, copy-email behavior, and the MAB game.

## Update Later

- Core identity, education, research interests, publication, teaching, contact links, and resume-backed details are already filled from `Resume_Mudit_Sharma.pdf`.
- The homepage uses separate light- and dark-theme portraits from `assets/`.
- Add future papers, talks, awards, datasets, and new collaborators as they become public.
- Add dated news at the top of `news.html`, then keep up to five latest entries on the homepage and its `future-profile.html` mirror. Use confirmed event dates, or clearly describe the date of a documented announcement or CV update.
- Keep accepted publications in the homepage and printable CV publication lists. Describe ongoing research as questions or directions.
- Add more detailed research notes and active directions in `research-interests.html`.
- Tune the hidden reward probabilities and game copy in `script.js` and `mab-game.html`.
- Add more real photos with descriptive alt text in `gallery.html`. Export a small copy (about 800px wide) for `src` and a larger one (about 1800px) for `data-full`.

## Current Structure

The homepage order is:

1. Introduction
2. Recent News
3. Selected Publications
4. Research Areas
5. Ongoing Research
6. About & Teaching
7. Contact
8. Research quote

The navigation links to Home, Research, Publications, News, About, Contact, and CV. The MAB game and gallery are available under More.

## Notes

- No build tools are required.
- Open `index.html` directly in a browser.
- The contact section is static and lists email, lab address, LinkedIn, GitHub, Google Scholar, ORCID, and collaboration topics.
- Dark mode is saved in the browser with `localStorage`.
