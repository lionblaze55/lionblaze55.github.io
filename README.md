# Joshua Faber's website

The source for https://lionblaze55.github.io/. Plain HTML and CSS, no scripts. There's no build step: edit a file, refresh the page.

- `index.html`: all the text, in page order
- `style.css`: colors and type at the top, then one block per section
- `img/`: screenshots. Replace a file and keep its name to update one
- `fonts/`: Mona Sans, under the license beside it

## Publishing

Push to `main` and GitHub Pages updates the site a minute or so later. If it doesn't, check that
Settings > Pages is set to deploy from the `main` branch, root folder.

## Adding a project

Copy an `<article>` in the Projects section of `index.html`, change the text, links and image, and add a row
to the "What each app connects to" table.
