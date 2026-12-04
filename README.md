# Squeeze McGee website

A static Hugo site (needs Hugo 0.123 or newer; the normal or "extended" build both work).

## Run it

```
hugo server
```
Open http://localhost:1313. To build the finished site into `public/`, run `hugo`.
Upload the contents of `public/` to any host (Netlify, GitHub Pages, school server).
Before publishing, set `baseURL` in `hugo.toml`.

## What to edit

| I want to…                         | Edit                                             |
|------------------------------------|--------------------------------------------------|
| Change email, socials, footer      | `hugo.toml`                                      |
| Change any text on the page        | the matching file in `content/sections/`         |
| Add / replace pictures             | put the file in `static/images/`, then use `images/yourfile.jpg` in a section |
| Change colours or fonts            | the variables at the top of `assets/css/main.css` |
| Hide a section                     | add `draft: true` to its file                    |
| Reorder sections                   | change `weight:` (lower = higher up the page)    |

Search the content files for `[` to find every placeholder that still needs your real details (school, team names, price, location, times).

## Add a new section

Create a file in `content/sections/`, for example `content/sections/05-reviews.md`
(or run `hugo new sections/05-reviews.md`). Pick a `type`:

| type       | what it shows                                   | fields |
|------------|-------------------------------------------------|--------|
| `text`     | heading, text, optional image and button        | body text, `image`, `alt`, `placeholder`, `side: left`, `button` |
| `features` | heading on the left, list on the right          | `intro`, `items` (`title`, `text`) |
| `steps`    | numbered steps in a row                         | `intro`, `items` (`title`, `text`, `image`) |
| `tags`     | big pills, good for "works with" lists          | `items` (plain words) |
| `gallery`  | photo grid with captions                        | `items` (`image`, `alt`, `caption`, `label`) |
| `team`     | round photos with name and role                 | `items` (`name`, `role`, `image`) |
| `faq`      | open/close questions                            | `items` (`q`, `a`) |
| `contact`  | order details, email button, socials            | body text, `items` (`label`, `value`) |

Fields every section has:

```yaml
title: Section heading
type: text
weight: 50        # position on the page
tone: paper       # paper | white | dark   (background)
nav: Reviews      # menu label; leave out to keep it out of the menu
```

For a gallery or team item without an `image`, a dashed placeholder box is shown, so the layout always looks right.

## Need a completely new layout?

Copy any file in `layouts/partials/sections/`, rename it (for example `reviews.html`), and use `type: reviews` in your content file.
