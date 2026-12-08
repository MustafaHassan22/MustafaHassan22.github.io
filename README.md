# Editing Mustafa’s portfolio

You can update the portfolio from GitHub.com. You do not need to clone the project, run a build, or publish it manually.

## Change the footer or other text

1. Open [`portfolio.json`](https://github.com/MustafaHassan22/MustafaHassan22.github.io/blob/main/portfolio.json).
2. Click the pencil icon to edit the file.
3. Change the value you want. The `footerCredit` field controls the short line in the footer.
4. Click **Commit changes** and commit directly to `main`.

GitHub Pages will update the site after it processes the commit. Refresh [mustafahassan22.github.io](https://mustafahassan22.github.io) a little later to see the change.

## Add or remove portfolio entries

The same file contains editable lists for `backendProjects`, `mobileProjects`, `experiences`, and `skills`. To add an item, copy a similar item in the right list, change its values, and keep the commas and quotation marks valid. To remove an item, delete that complete object from the list.

You can also edit the `hero`, `about`, `education`, and `contact` values in that file. Leave the minified `.js` and `.css` files alone for normal content changes; GitHub Pages reads the updated JSON automatically.
