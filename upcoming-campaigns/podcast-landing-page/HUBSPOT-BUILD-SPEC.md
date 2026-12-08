# Perpetual Wealth Podcast page: HubSpot build spec (Dec 8, 2026)

**Status:** Draft. Do not publish until Rachel approves (Whitney for compliance, Patrick for concept).
**Mockup (noindex, draft footer):** https://rglaittli.github.io/upcoming-campaigns/podcast-landing-page/
**Production URL:** https://learn.paradigmlife.net/podcast (decided Dec 7). The old WordPress page at paradigmlife.net/podcast stays up for now.
**Later:** GoDaddy forwarding for perpetualwealthpodcast.com becomes a 301 to the URL above (Dan).
**Replaces:** the Dec 5 spec, `hs-richtext-body.html` and the old `hs-head*.html` files. Those are out of date.

## Page settings
| Field | Value |
|---|---|
| Page name | Perpetual Wealth Podcast \| Home |
| Domain + slug | learn.paradigmlife.net + `podcast` |
| Title tag | `Perpetual Wealth Podcast \| Patrick Donohoe` |
| Meta description | `Listen to The Perpetual Wealth Podcast with Patrick Donohoe. Weekly episodes on cash flow, financial freedom, and rebuilding the system under stress.` |
| Indexing | Indexable. No noindex anywhere (head.html has none). |
| Canonical / og:url | `https://learn.paradigmlife.net/podcast` |
| OG image | Upload `og-share.png` (1200 x 630) to HubSpot Files, paste its URL in the 3 `[OG IMAGE URL]` spots in head.html |
| Head HTML | `head.html` (meta, canonical, Open Graph, Twitter, Montserrat font link, black page background, JSON-LD) |

JSON-LD (in head.html): Organization, Person (Patrick), PodcastSeries (webFeed = Riverside RSS), 6 PodcastEpisodes (E.490 to E.485), FAQPage (8 questions, same text as the page), BreadcrumbList. All URLs use learn.paradigmlife.net/podcast. The old Organization `logo` URL returned a 404, so it was removed.

## How the blocks are built
- 11 Rich text blocks, each 2 to 6.5 KB. Tables and `<div>` tags with inline styles only. No `<style>`, classes, JavaScript, `<details>` or SVG in the body.
- Responsive without media queries (cards wrap with inline-block). Checked at 1440 px and 390 px wide: no horizontal scroll.
- Not used on purpose (HubSpot Rich Text can strip them): the sticky header, the quote carousel (quotes are now a static grid), the hamburger menu, and the FAQ accordion (answers are open).
- The Spotify iframe is alone in block 2 in case HubSpot strips it. A text link sits under it as a fallback.
- Fonts: Montserrat from Google Fonts via head.html, with Arial as the fallback. The page still reads fine if the font does not load.
- Images: `build.py --base <hubspot-files-folder-url>` rewrites every image URL at once. `--og <url>` fills the share image.

## Link verification (Dec 8, 2026, all checked live)
| Item | Correct (used on page) | Old / dead (removed) |
|---|---|---|
| Apple show | https://podcasts.apple.com/us/podcast/the-perpetual-wealth-podcast/id265016383 (iTunes lookup: "The Perpetual Wealth Podcast", feed = Riverside, 485 episodes) | id1494982325 = "The Perpetual Wealth Strategy Podcast" (old Libsyn feed) |
| Spotify show | https://open.spotify.com/show/08iIRqJgT7X9UnbrHGF9A3 (latest = E.490) | show/2h4fJ5RGR5QsoMrLOB8SVs = "The Perpetual Wealth Strategy Podcast" |
| YouTube channel | https://www.youtube.com/@ParadigmLife | |
| YouTube playlist | https://www.youtube.com/playlist?list=PL6ZUhtyHuVhFnPyTljFU4SmhOzaZYnqKh ("The Perpetual Wealth Podcast - All Episodes") | |
| RSS | https://api.riverside.com/hosting/abvBf7Gm.rss | Libsyn feeds |
| Dead platforms | | Stitcher and Google Podcasts (not on the new page) |
| Episode links | Apple deep links for E.490 to E.485 and the 6 FAQ episodes, plus 6 YouTube video links (E.490 bLzTQc0XJe0, E.489 HAMFvo1abhY, E.488 wCmFzChgZ_Y, E.487 _JLNyOwGNJU, E.486 VHeVcar4oCg, E.485 eOf9bsAOU9U), plus 3 in the Watch cards | |
Result: 26 unique outbound links, all return HTTP 200 (see `verify/link-check.txt`).

## What changed from the Dec 5 mockup
- Latest episode is now **E.490 What Warren Buffett Knew About Human Nature**. The page said E.486. Episode list is E.490 to E.485 (was E.486 to E.483).
- Added episode art and Apple, YouTube links for E.487 to E.490.
- Copy rules applied:
  - Hero: removed "a bad plan" (now "a bad investment or a bad job").
  - FAQ 3: removed "retirement."
  - E.484 summary dropped. It used "plan."
  - Quote 4 ("So many plans are really accumulation focused...") dropped. It uses "plans." Six quotes remain.
- CTA is now **Take the WealthScore™ Quick Start** -> https://live.paradigmlife.net/4BgHc4t. It was the portal WealthScore link.
- Removed from the page: the internal bar, the draft pill, the HubSpot form placeholder box, the "Draft" footer text, the sticky header pill.
- **New og-share.png** (1200 x 630). The old one had the tagline printed over the logo and used a default font. The new one has the podcast lockup, ghosted shield, tagline in Montserrat, and a small gold rule. No Paradigm Life name or logo. The old file is kept in `verify/og-share-OLD-overlap.png`.
- Footer disclosure: "Educational content only. Not tax or investment advice."
- Added the RSS link, and "listen wherever you love your podcasts" in the hero and above the listen buttons.
- E.483 is no longer in the episode list. It is still in the Watch on YouTube cards, which were left as they were.

## Decisions needed
1. **Quick Start short link attribution.** live.paradigmlife.net/4BgHc4t forwards with `utm_source=paradigmlife-blog`, `utm_content=quick-start-cta`. Podcast clicks would be counted as blog clicks. Better: build a podcast short link in HubSpot's tracking URL builder (Source = Other campaigns, plus a free-text detail) and swap it into block 11.
2. **E.483 YouTube thumbnail** shows the Paradigm Life wordmark in its corner. The podcast brand rule is podcast logo only. The Watch on YouTube section was locked ("do not change without Rachel asking"), so it is unchanged. Swap the thumbnail or the card if she wants it clean.
3. **Quote 4 and the E.484 summary** were dropped for the word "plan." Patrick's quote is verbatim. Keep it only if Rachel makes an exception.
4. **Strategist link** keeps its older UTMs (`utm_source=podcast-page...`). Fine to leave, or rebuild as a HubSpot short link.
5. **Newsletter signup form.** The old placeholder is gone. Add a HubSpot form under the CTA only if Patrick wants one.
6. **E.490 title** in the Riverside feed has no "E.490" in the name ("What Warren Buffett Knew About Human Nature"), unlike E.480 to E.489. The page uses "E.490 ..." Rachel may want to make the feed title match.
7. **Compliance and copy sign-off** (Whitney, Trinity) before publishing, as on the earlier spec.

---

## v2 (Dec 8, 10:30 AM MT): auto-updating episodes + site template
- **Template:** Paradigm Life website template (site header and footer). Removed our top bar/nav from block 1 and the footer from the last block. Blocks fit the content width. They go in one full-width, 1-column section with a black background.
- **Episodes:** the HubSpot **RSS listing** module, pointed at the Riverside feed (external), sits between block 07 (heading) and block 08 (all-episodes buttons). Static episode blocks moved to `blocks-fallback/` (A to C).
- **YouTube:** the 3 hardcoded video cards are replaced with a YouTube playlist player (embed of PL6ZUhtyHuVhFnPyTljFU4SmhOzaZYnqKh). The old cards are kept as `fallback-D`. The channel "uploads" list was not used because it includes #shorts.
- **No episode numbers** are hardcoded anywhere in the blocks (hero, player note). The JSON-LD no longer lists individual episodes, since they would go stale. It keeps Series, Person, FAQ and Breadcrumb.
- **head.html** now also carries a `<style>` block for the RSS module (`.hs-rss-*` classes). It drops the `body{background:#000}` rule so the site template isn't affected.
- **Images:** 4 needed (`og-share`, lockup, hero background, host photo), plus 9 only for the fallback blocks. The shield mark is no longer used.

### RSS module facts (HubSpot docs, checked Dec 8, 2026)
- Fields: external RSS URL, max posts (default 5), include featured image, show author + attribution text, show summary + summary character limit (default 200) + clickthrough text ("Read more"), show publish date + format (short, medium, long, `MMMM d, yyyy 'at' h:mm a`, `h:mm a 'on' MMMM d, yyyy`) + indicator text ("posted at").
- **External feeds don't display featured images**, so no episode art (`itunes:image`) in the list.
- Needs Marketing Hub or Content Hub Professional/Enterprise, and a template with drag-and-drop areas for the module to show up in the page editor.
- **The Riverside feed has no `<link>` on its episodes** (checked Dec 8). Titles and "Read more" have nowhere real to go, so the clickthrough text is blank, and the CSS disables empty links.
- **What shows in the list comes straight from Riverside:** the episode title and the first ~200 characters of the show notes. Today that means "What Warren Buffett Knew About Human Nature" (no E.490), "E. 488" (extra space), and E.486's summary starting "Episode: Cash Flow is the Gate ...". Fix those in Riverside if wanted. Copy rules now apply to show-note openings too.
- **Feed check:** first 200 characters of the 6 newest episodes contain no banned words.

### Auto-updates vs not
| Auto-updates | Does not |
|---|---|
| RSS episode list (6 newest from Riverside, refreshed by HubSpot) | Hero, quotes, "What you will hear", host, FAQ, CTA (evergreen copy) |
| Spotify player (newest episode first) | FAQ episode recommendations (E.477, E.478, E.475, E.483, E.486, E.481): still valid, but hand-picked |
| YouTube player, **only when the episode is added to the All Episodes playlist**. As of Dec 8 the playlist is missing E.490, E.488, E.487, E.486, E.485, E.484 (zzsVsAlrHis) and E.483. E.489 is the newest one in it, followed by E.482. | |
