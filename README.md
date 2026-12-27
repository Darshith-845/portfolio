# Darshith Shetty portfolio

One page: `index.html`, with the photos in `images/`. Fonts load from Google Fonts. No build step and no libraries.

## Deploy
Vercel deploys the `main` branch. Any static host works: upload this folder as it is.

## Edit
All the text is plain HTML in `index.html`, section by section: the hero, the test story, the receipts (numbers), selected work, the lab cards, the path timeline, the photos, beliefs and contact.

- A number in the receipts rolls in from a `[[N:...]]`-style digit roller. To change one, copy an existing `.fig` block and edit its digits: each digit is a `<b style="--v:7">` column, where `--v` is the digit shown.
- Photos open full size from `images/`. Keep the `width` and `height` on each `<img>` so the page doesn't jump while loading.

## Motion
Everything moving is plain CSS and JavaScript at the bottom of the file. It turns off for visitors who ask their system for reduced motion, and the page still reads in full if JavaScript doesn't run.
