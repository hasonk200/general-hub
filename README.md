# Dicky Web Hub

Personal landing page for Dicky's web tools: one HTML file, no build step.

## Live site

https://hasonk200.github.io/general-hub/

## What is on the page

- **Today as a road**: a 24-hour strip from midnight to midnight. The sky follows the real sunrise and sunset, and the rider stands at the time it is now. It redraws once a minute. Places are listed in `places` (Toronto and Hong Kong); in any other time zone the strip shows a plain day without sunrise and sunset times.
- **Search**: press `/`, type, then Enter opens the first result. Arrow keys move through the list and Esc clears it.
- **最近開過**: the last eight tools opened in this browser, kept only in this browser.
- **Appearance**: the button at the top right switches between system, light and dark.

## Add a new tool

Edit the `sites` array near the bottom of `index.html` and add another line with:

- `title`
- `description`
- `icon`: a file in `icons/` (square, about 22% rounded corners) or an emoji
- `group`: one of the shelves (返工同外送, 飲食同身心, 筆記同額度); a new name makes a new shelf
- `words`: extra words the search should find, such as an English name
- `href`
- `short` (optional): a shorter name for the 最近開過 row
