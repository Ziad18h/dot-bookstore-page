# Dot Bookstore: Website Overhaul Proposal

Author: Ziad Albanna · Full-Stack cohort · 1 January 2027

## 1. Today's site: what it has, and 3 problems from my audit

Dot Bookstore's current site is a small set of hand-edited HTML pages: the book list is typed
by hand, it goes out of date, the pages are slow on a phone, and there is no way to order a book
or to ask to be told when it is back on the shelf. Before writing this proposal I published a
first version of the new homepage at <https://ziad18h.github.io/dot-bookstore-page/> and audited
it with Lighthouse (Mobile) on 1 January 2027. This is a separate run from the Lighthouse
numbers the brief gives for the old site (Performance 38, Accessibility 72, Best Practices 75,
SEO 80); those belong to today's hand-edited site and are the ones Part A answers below. Three
problems came out of the audit of my page. The hero
image has no `alt` attribute, so a screen-reader user hears nothing where the picture is. The
document has no meta description, so a Google result for the shop shows whatever text Google
picks. And the page asks for `/favicon.ico`, which does not exist, so every visit logs a 404 in
the console.

## 2. Lighthouse audit

Lighthouse 12.8.2, Mobile, run on <https://ziad18h.github.io/dot-bookstore-page/> on 1 January 2027.
These four scores are the new page's audit; they are not the old site's numbers quoted in the brief
and answered in Part A.

| Category | Score | Top finding | Fix |
| --- | --- | --- | --- |
| Performance | 100 | LCP 0.9 s, CLS 0, TBT 0 ms; the only weight is the hero SVG and one stylesheet | Keep the page static and small; add `fetchpriority="high"` to the hero image |
| Accessibility | 91 | `body > section.hero > img.hero-image` has no `alt` attribute | Add `alt="Dot Bookstore shelf with three featured books"` to that image |
| Best Practices | 96 | Browser console: 404 on `https://ziad18h.github.io/favicon.ico` | Add a `favicon.ico` at the site root, or a `<link rel="icon">` in the head |
| SEO | 82 | Document does not have a meta description | Add a one-sentence meta description naming the shop, the city and what it sells |

![Lighthouse Mobile scores for the live page: Performance 100, Accessibility 91, Best Practices 96, SEO 82](images/lighthouse-before.png)

Two smaller findings worth fixing in the same pass: GitHub Pages serves `styles.css` and the hero
image with a 600-second cache, and the stylesheet blocks the first render.

## 3. Goals

- Performance 90+ on Mobile Lighthouse, with LCP under 2.5 s on a mid-range Android phone.
- Accessibility 100 in Lighthouse, with zero image-alt, contrast and form-label failures on every page.
- SEO 100, with a unique title and meta description on every page, and catalogue search returning
  its first result in under 2 seconds against a 1,000-book catalogue.

## 4. Proposed site pages and features: static or full-stack, and why

- **About, contact, opening hours, home:** static HTML and CSS on GitHub Pages. The content is the
  same for every visitor and changes a few times a year, so there is nothing to compute and nothing to store.
- **Catalogue:** full-stack, a front end reading from an API over a database. Prices, covers and
  stock change every week and customers need to search, so the list cannot be a hand-edited page.
- **Notify me form:** full-stack. The email and the book have to be stored, de-duplicated and
  answered with a confirmation, and that cannot live in a static page.
- **Ordering:** out of scope for this phase; the proposal only prepares the data for it.

So the site is one static shell around one small dynamic service, not two separate websites.

## 5. Tools

- HTML, CSS and a little JavaScript for the static pages, hosted on GitHub Pages.
- Node.js and Express for the API, PostgreSQL for books, stock and notify-me requests.
- Git and GitHub for the code, branches and pull requests; Lighthouse in Chrome DevTools before
  and after every phase.
- Later, a small transactional email service for the notify confirmations.

## 6. Plan: phases 1, 2, 3

1. **Phase 1, week 1, the shell.** Home, About, contact and hours as static pages, a favicon, a
   meta description and alt text on every image, served over https on GitHub Pages. Ships when
   Lighthouse is 90+ on all four categories on Mobile.
2. **Phase 2, weeks 2 and 3, the catalogue.** The books table, the search endpoint and the catalogue
   page reading from it, with a CSV import so the owner updates stock in a spreadsheet.
3. **Phase 3, week 4, the form and the polish.** The Notify me form posting to the same API, the
   confirmation email, a final accessibility pass and a short README so the next developer can run it.

## 7. How we work: branches, pull requests, reviews, who merges

- `main` always deploys. One branch per change, named for the change, such as
  `docs/overhaul-proposal` or `feat/catalogue-search`.
- Nothing is committed to `main` directly. Every change arrives as a pull request that says what
  changed and how it was tested.
- A teammate reviews the pull request, leaves at least one comment on a line and requests a change;
  the author pushes the fix to the same branch, and the reviewer approves.
- The author merges, deletes the branch, and the site redeploys from `main`.
- This proposal itself went through that flow: branch `docs/overhaul-proposal`, a pull request, a
  review comment and a fix commit, then merged into `main`.

## 8. Risks

- **The catalogue goes stale again.** The owner updates a spreadsheet, and the import script is the
  only way data reaches the database, with a weekly check that the site and the spreadsheet agree.
  If the import fails, the site keeps the last good copy and the failure is reported.
- **The notify-me list collects addresses nobody answers.** The page states when the email will
  arrive, the list is exported and answered weekly, and addresses that were never used are deleted
  after twelve months.

## Part A answers

### A1. Static site or full-stack, page by page

The About page is static: it is the same for every visitor, changes a few times a year, and HTML
and CSS on GitHub Pages is enough to host it for free. The catalogue should be a full-stack app,
because prices, covers and stock change every week and customers need to search a list that has to
come from a database rather than a hand-edited file. The Notify me form also needs the back end:
the email and the book have to be stored somewhere and the customer expects a confirmation, which a
static page cannot send. So the site is a static shell with one small dynamic service behind the
catalogue and the form.

### A2. The three most important problems in the old site's audit

The brief's Lighthouse run on the old site gives Performance 38 with LCP 7.8 s, and that is the
worst of the three: a customer on a phone waits almost eight
seconds for the first screen, and most people leave before the 2.4 MB hero photo finishes loading.
The fix is to resize and compress that photo to about 200 KB in WebP, serve it at the size it is
shown, and lazy-load everything below the fold. Accessibility 72 hurts the customers who can least
work around it: light grey text on white is unreadable in daylight or for an older reader, and
covers without alt text give a screen-reader user nothing, so raise contrast to at least 4.5:1 and
write alt text for every cover. Best Practices 75 comes from the page loading over `http://`, which
makes browsers mark the shop "not secure" and can break the form, so serve everything over https
with a redirect. SEO 80 is worth fixing in the same pass, because a meta description is a
five-minute change, but it costs search traffic rather than sales on the first visit.

### A3. Build order, and how the team uses Git

Build first the part that stops customers leaving: a fast static home page with About, contact and
hours, correct alt text, meta descriptions and https, because it is cheap and it clears the three
problems above. Second, build the catalogue with its database and search, because that is the part
the owner actually asked for and it needs the longest testing. Third, add the Notify me form on top
of the same API, since it reuses the database and the email sending the catalogue already needs.
The team works on one branch per change, opens a pull request for every change, and has a teammate
review it and request at least one change before the author merges, so nobody's work is overwritten
and `main` always runs.
