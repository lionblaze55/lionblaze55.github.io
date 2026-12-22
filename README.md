# Joshua Faber's website

The source for https://lionblaze55.github.io/. Plain HTML and CSS, no scripts. There's no build step: edit a file, refresh the page.

- `index.html`: the front page
- `projects.html`, `work.html`, `ethos.html`, `linux.html`: one page per tab
- `style.css`: colors and type at the top, then one block per page
- `img/`: screenshots. Replace a file and keep its name to update one
- `fonts/`: Mona Sans, under the license beside it

## Publishing

Push to `main` and GitHub Pages updates the site a minute or so later. If it doesn't, check that
Settings > Pages is set to deploy from the `main` branch, root folder.

## Adding a project

Copy an `<article>` in `projects.html` and change the text, links and images. Its background color is set by its
id under "Projects" in `style.css`. Then add its icon to the row at the top of that page, and a row to the
"What each app connects to" table in `ethos.html`.

## Adding a tab

Copy a page, then add a link to it in the `<nav>` at the top of every page. The header and footer are repeated in
each file, so a change to either goes in all of them.

## Printing

`work.html` prints as a black-on-white resume.
