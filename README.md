# Joshua Faber's website

The source for https://joshfaber.com/. Plain HTML and CSS, no scripts. There's no build step: edit a file, refresh the page.

- `index.html`: the front page
- `projects.html`, `work.html`, `linux.html`, `ethos.html`: one page per tab
- `404.html`: shown for an address that doesn't exist
- `style.css`: colors and type at the top, then one block per page
- `img/`: screenshots. Replace a file and keep its name to update one
- `fonts/`: Mona Sans, under the license beside it
- `CNAME`: tells GitHub Pages to serve the site at joshfaber.com

## Publishing

Push to `main` and GitHub Pages updates the site a minute or so later. If it doesn't, check that
Settings > Pages is set to deploy from the `main` branch, root folder.

After changing `style.css`, raise the number in `style.css?v=` at the top of each page, so browsers fetch the new one
right away.

## Adding a project

Copy an `<article>` in `projects.html` and change the text, links and picture. The picture links to the
project's website too. Games and phone apps each have their
own grid. The first six games are three to a row and the ones after that are four to a row. The first three apps are
three to a row, and the rest are four to a row. With a different number of either, change `.games` or `.apps` in
`style.css` to fill the last row. Then:

- add it to the list of names at the top of that page
- update the counts: "Eighteen projects" in `projects.html`, "ten games and seven Android apps" in `index.html`
- add it to the "What they connect to" table in `ethos.html`, in the row that uses the network for the same things

## Adding a tab

Copy a page, then add a link to it in the `<nav>` at the top of every page. The header and footer are repeated in
each file, so a change to either goes in all of them.

## Printing

`work.html` prints as a one-page, black-on-white resume with the contact details on top. The print rules are at the
end of `style.css`.
