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

---

## Two languages (English + Dutch)

English lives at `/`, Dutch at `/nl/`. A small **EN | NL** switch sits in the header and always links to the same page in the other language.

- Every file in `content/` has a Dutch twin with `.nl` before `.md`: `01-hero.md` (English) and `01-hero.nl.md` (Dutch). Edit both when you change something.
- Keep `weight`, `type` and `draft` the same in both files of a pair.
- To add a new section or product, create **both** files, otherwise it only appears in one language.
- Button texts and other fixed words ("See details", form labels, ...) live in `i18n/en.toml` and `i18n/nl.toml`.
- The tagline, description and footer note per language are in `hugo.toml` (`[languages.nl.params]` for Dutch).
- Product links written as `/products/xyz/` automatically become `/nl/products/xyz/` in the Dutch files.

## Reservation form

The section is `content/sections/12-reservation.md` (and `.nl.md`). It is a draft and stays hidden until you finish the steps below.

1. Make a free account at **formspree.io**, create a form, and copy its URL (it looks like `https://formspree.io/f/abcdwxyz`).
2. Paste it in `hugo.toml` under `[params.reservation]` as `endpoint`.
3. Delete the `draft: true` line in both reservation files.
4. Send a test reservation from the live site. Formspree emails you each one and keeps them in its dashboard. You may need to confirm your email address in Formspree first.

Using Web3Forms instead? Set `endpoint = "https://api.web3forms.com/submit"` and put your key in `access_key`.

Options, prices and the "what happens next" steps are plain text in the reservation file. Add a third option by copying one of the `options:` entries.

## Google search

- `google_site_verification` in `hugo.toml`: paste the code Google Search Console gives you (HTML tag method).
- The site publishes `sitemap.xml` automatically. Submit that address in Search Console.
- Each page has a title, description, language links (hreflang) and structured data for search engines. Set `price:` in a product file to include its price.
