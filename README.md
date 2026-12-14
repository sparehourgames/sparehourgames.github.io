# Spare Hour Games website

The website of Spare Hour Games, a one-person hobby game studio, served by
GitHub Pages at https://sparehourgames.github.io/ .

- `index.html`: the home page, with the studio's games and links.
- `zoomies/privacy.html`: the privacy policy for Zoomies (Android).
- `testers.html`: "Become a tester" page for the Zoomies closed test on Google Play
  (join the Google Group, opt in, install), linked from the top of the home page.
  GitHub Pages also serves it at `/testers`.
- `404.html`: the page GitHub Pages shows for a missing URL.

Plain HTML and CSS with no build step, no scripts, no outside fonts and no
analytics. `.nojekyll` tells GitHub Pages to publish the files as they are.
Links between pages are relative, so the folder can be previewed from any
static server or sub-folder (except `404.html`, whose links start at the site
root because GitHub Pages serves it at whatever URL was missing).

Contact: sparehourgames@gmail.com
