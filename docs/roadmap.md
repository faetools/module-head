# Roadmap

Work not yet done in this module.

## What search engines read

- **Robots per page.** Every page asks to be indexed. Let a page say
  otherwise, leave out the print format, which the `outputformat` partial is
  there to tell, and write `robots.txt` to match.
- **Only claim a search where there is one.** The schema.org graph names a
  search at `/?s=` on every site.
- **Warn about the length of titles and descriptions.** `seo/title` and
  `seo/description` work out how far they are off, and say nothing yet.
- **More of the schema.org graph.** Comments and their number, videos, what
  may be read aloud, an organization that is a shop or a corporation, a site
  that is about a person, and the logo as the home page's image where it has
  none. Always have a publishing date.
- **An author's ID that gives nothing away.** It is the MD5 hash of the
  email address, which Yoast advises against.
- **Test the site verification of Google.**

## What social networks read

- **More Open Graph tags:** `og:audio`, `og:video`, `og:see_also` for a
  series, and `fb:admins`.
- **Twitter's Player Card and App Card.**
- **A smaller image as thumbnail** than the featured one.

## What browsers read

- **A Content Security Policy** of the module's own.
- **An app on the home screen.** Link a manifest where the site has one.
- **Load TeX with the bundlers**, not with `inject/tex`.
- **Fonts.** See whether they show without the preload links that
  authenticgermanlearning.com once had, now that PostCSS adds them.
- **Feeds on every page.** Link the site's RSS feed, and its podcast's, from
  each page, not from lists alone.

## The site's settings

- **Language from locale.** Have the site name its locale alone, and take the
  language from it.
- **Pages of authors.** Make a taxonomy of the authors, so that each has a
  page to link to.
