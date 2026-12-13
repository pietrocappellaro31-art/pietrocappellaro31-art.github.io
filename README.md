# Two Tomorrows website

A static site: `index.html` plus `media/` (24 films and posters) and `og.jpg`. No build step and no server needed.

## Turn revenue on (about 15 minutes)
Open `index.html`, find `const CONFIG` near the top of the last `<script>`, and fill in:

- `links.*`: one payment link per product (Stripe Payment Links, Lemon Squeezy, Gumroad or Ko-fi). Any key left empty shows an "opening soon" form that collects emails, so nothing breaks.
- `newsletterEndpoint`: the form URL from your email tool (Buttondown, Kit, Beehiiv or Formspree). The site POSTs `{email, source, page}` as JSON.
- `briefEndpoint`: a Formspree, Basin or Getform URL for commission briefs. Until it's set, visitors get their brief as text to copy and DM you.
- `email`: your studio email, shown on the brief screen.
- New link keys: `presented_week`, `cameo`, `series_month` (brand placements; until set, these buttons open the brief form pre-filled from the live preview), `license` (license a film), `dilemma` ($39 animated dilemma), `team_library`, `ppv` (pay-per-view runs), `dilemma_express` ($79 Ask the crowd), and `tip` (the footer tip link only appears once it's set).

## Books
In `index.html`, find `const BOOKS` and fill in each book's `title`, `subtitle`, `blurb` and `amazon` link. For a real cover, put a 2:3 image in a `books/` folder and set `cover: 'books/vol1.jpg'`. The placeholder note disappears once every book has a title. Optional: set `CONFIG.amazonTag` to your Amazon Associates tag (the site then adds the required disclosure).

## Put it online for free
- **Netlify:** drag this folder onto app.netlify.com/drop.
- **Cloudflare Pages:** create a project, then upload this folder.
Then add your domain and put the link in your Instagram bio.

## Add new films
Copy `<ID>.mp4` (540×960) and `<ID>.jpg` into `media/` and add an entry to the `FILMS` array in `index.html`.
