# Per-title book pages — the pattern

Every book title Big Hook Media Inc. publishes gets its own book webpage on
this site. Julie approved the pattern on Dec 31, 2026, using the mockup of
*The Metal Dragon*'s page (Muse Space: `the-metal-dragon-book-page-mockup`)
as the template.

## Architecture (settled with Julie, Dec 31, 2026)

- Each title lives at **bighookmedia.com/books/<slug>/** — a subfolder of
  this site, NOT a subdomain. One GA4 property, one Search Console property,
  per-imprint content groups.
- In this repo, a title page is a static page at `books/<slug>/index.html`.
- Each title's own domain (e.g. themetaldragon.com) **301-redirects** to its
  page here once the domain's DNS is in hand.

## Page pattern (from the approved mockup)

1. Publisher header / breadcrumb back to the house
2. Cover
3. Story blurb
4. Release countdown (for forthcoming titles)
5. ISBN block with a format toggle (eBook / paperback)
6. "Add to Calendar" links for release dates (Google Calendar + .ics) —
   Julie's standing rule for any dated item on any of her sites
7. Chapter list
8. Bibliographic details
9. Author block
10. Kit signup placement (the title's own list where one exists)
11. Cross-sell strip of other house titles

## House rules

- Legal name: **Big Hook Media Inc.**
- Public copy presents an independent publishing house. Do NOT present
  Julie (or Mike) as the founder/owner of the publisher — they are authors
  on its list.
- No gnome imagery on book pages (SEVEN HATS business line excepted where
  the title itself is a SEVEN HATS title).

## Titles

| Title | Slug | Page needed by | Notes |
|---|---|---|---|
| The Metal Dragon (J. A. Vizjerei) | the-metal-dragon | **Feb 14, 2027 launch** | Girl In Paris imprint; themetaldragon.com redirects here |
| Brand Like A Girl (Julie M. Adams) | brand-like-a-girl | — | Also has brandlikeagirl.com |
| Escaping The Tooltrap (Julie M. Adams) | escaping-the-tooltrap | — | Also has thetooltrap.com |
| Bodo: The Tale of the Woodcarver's Dog (M. D. Adams & L. E. Adams) | bodo | New Little Red Hat edition | Cover pending; new ISBN |
| Bella The Staging Bee (Lilly Adams) | bella-the-staging-bee | — | Little Red Hat Books; bellathestagingbee.com |

## Staged-first workflow (Julie's rule, Dec 31, 2026)

Every new title page is built **STAGED first** and flips live only at Julie's word:

- Staged pages live under **/staging/books/<slug>/** (staged catalogue index at
  /staging/books/). Julie reviews them there.
- A staged page carries an unmissable red **"STAGED — NOT LIVE"** banner pinned
  to the top, a `[STAGED]` prefix in its browser tab title, and
  `noindex, nofollow`. It is NOT in the sitemap, NOT linked from the public
  site, and /staging/ is disallowed in robots.txt.
- Cover image files live at their final /books/<slug>/cover.jpg paths from the
  start (unlinked, unindexed) so a flip never has to move binaries.
- **Flip procedure** (at Julie's word, per title): move the page from
  staging/books/<slug>/ to books/<slug>/, strip the banner + noindex + [STAGED]
  title prefix, point its links at /books/, add the URL to sitemap.xml, add
  public links (catalogue index, homepage, cross-sell strips), then request
  indexing in Search Console. (Dec 31, 2026 note: stray live-worded copies of
  the pages sit at the public books/<slug>/ paths behind a force-404 shield in
  the repo-root _redirects file, left over from a push that executed after its
  cancellation. Julie's decision: leave them shielded; each flip overwrites its
  stray copy when the page moves in, and the flip must also delete that title's
  line from _redirects or the shield will keep 404ing the live page.)
- **INTERNAL-DATA STRIP (hard rule, Julie, Dec 31, 2026):** staged pages carry
  internal marketing data because they are Julie's review surface — that data
  must be REMOVED before a page flips live; the public never sees marketing
  plans. Flip = strip strategy rationale, list-building language, launch-plan
  notes, working-cover / missing-item notes, and anything not-yet-public, then
  re-read the public page end to end for internal data before calling the flip
  done. Reader-facing versions of the facts are fine; the strategy framing is
  not. Known internal data currently on staged pages (strip or rewrite at
  flip):
  - The Metal Dragon: "the reader magnet that builds the Paris Letters list";
    "The Metal Dragon is free because it has a job: to hand Book 1 a waiting
    audience"; "Working cover — final polish before launch"; "The Paris
    Letters signup opens here at launch" (placeholder note).
  - Bella's Treasure Journal: the "private access while distribution is set
    up — the public buy link will land on this page" availability note
    (replace with the real buy link or a reader-facing line).
  - Bodo: the "New edition in preparation" panel and "signup opens here with
    the new edition" note (replace with the edition's real cover, ISBN, date,
    and buy links when they exist).

Current state (Dec 31, 2026): all six title pages + the catalogue index are
STAGED, awaiting Julie's review — /staging/books/ on bighookmedia.com.
