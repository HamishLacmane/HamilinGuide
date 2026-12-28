# PROJECT_LOG — HamilinGuide

**Append-only.** Add new entries at the bottom; never edit or delete past lines (if something turns out wrong, add a new line saying so). Record key changes, decisions, gotchas, and things Hamish asked for. Format: `- YYYY-MM-DD — [change|request|decision|bug|todo] text`.

`CLAUDE.md` explains how the site works; this file records *what happened and when*. Data refreshes come from `../hamilin-star-db` (see its own log for the batch detail). Site copy is Hamish's own voice — don't write it for him.

_Entries up to 2026-10-10 were backfilled from memory notes and CLAUDE.md history — dates are the ones recorded there._

## Log

- 2026-08-09 — [decision] Deliberate Michelin Guide parody; fixed Michelin palette (white / #191919 / #BA0B2F), no palette switcher.
- 2026-08-13 — [change] Real build: card grid, modal, filters (country/city/cuisine + min stars). Category colour belongs on the modal badge, not the card border. 📕 favicon + SEO.
- 2026-08-14 — [change] Real data pipeline (`data/guide.json` from `export_guide.sql`). Sections show 5 cards with "Show all". Hamish's intro copy supplied. About page added.
- 2026-08-18 — [request] Added Amazing Value and Overrated categories; Overrated hidden on the homepage and excluded from "All". Per-restaurant Tabler icons rendered on card and modal.
- 2026-08-19 — [decision] Gelato Guru colour confirmed final at #03cafc (known ~1.9:1 contrast, accepted). "Buy me a gelato" link added; About-page link added under the intro in accent red.
- 2026-08-27 — [request] Support link switched from PayPal.me to buymeacoffee.com/hamilingui6.
- 2026-08-30 — [request] Country/City/Cuisine filters made multi-select; Min stars toggle given the same chevron (red to match its border).
- 2026-08-30 — [request] Guide Comment feature: markdown-lite comments rendered in the modal. Comment moved above the ratings; every category shown as a badge (opened-from section first); cuisine tags dropped from the location line; map-pin icon on "View on Google Maps".
- 2026-08-30 — [bug] Modal always showed the alphabetically-first category regardless of which card was clicked; fixed by passing the section key through.
- 2026-08-30 — [todo] Open: placeholder comment text looks identical to a real comment. Awaiting Hamish's decision.
- 2026-09-19 — [change] Data re-export for the 2–19 Sep visits batch.
- 2026-10-01 — [change] Data re-export for the 23–30 Sep visits batch.
- 2026-10-10 — [request] Hamish asked for an append-only PROJECT_LOG.md per repo. Created this file.
- 2026-10-10 — [bug] Four commits (2026-09-19 and 2026-10-01 data-refresh PRs, both repos) carried a `Co-Authored-By: Claude` trailer, against Hamish's standing no-trailer rule for Hamilin repos (a harness attribution reminder arrived and should have yielded to that rule). Already merged; history not rewritten. No trailer on Hamilin commits going forward.
- 2026-10-11 — [change] Data re-export for the October visits batch (3/7/9 Oct): Suraj Sweet Mart new/updated dishes (Pane Cunzato has no Guide category so isn't in guide.json). Not yet committed.
- 2026-10-11 — [request] Hamish asked for the agents to be stored in git with their projects. Added `.claude/agents/hamilin-import-agent.md`, `.claude/agents/hamilin-export-agent.md` and `AGENTS.md` (identical copies in HamilinStar and HamilinGuide). Not yet committed.
- 2026-10-25 — [change] Import agent prompt updated (usual-orders shorthand); copy kept identical with the other repo and the working copy. Not yet committed.
- 2026-10-25 — [change] Agent prompts + AGENTS.md updated: temp files only inside the current project folder (Hamish's rule). Copies kept identical. Not yet committed.
- 2026-10-25 — [change] Re-exported data/guide.json (70 restaurants, was 69; Pane Cunzato now has a Guide category) after the 14-24 Oct 2026 visits batch. Not yet committed.
- 2026-11-01 — [change] Re-ran guide export after the Nando's Cabot Place visits (28 and 29 Oct 2026, 4 reconfirmed dishes); guide.json 70 records, output byte-identical to the committed data (no exported field changed). Not yet committed.
- 2026-11-08 — [change] Re-ran guide export after the 2-7 Nov 2026 visits batch; guide.json 70 records, output byte-identical to the committed data (no Guide field changed). Not yet committed.
- 2026-11-16 — [change] Re-exported guide.json (71, was 70): adds The Veg Box Cafe (Top Picks, Still Cooking). Not yet committed.
- 2026-11-19 — [change] Re-ran guide export; guide.json still 71 records but changed: Nando's Canary Wharf - Cabot Place Sunset Burger tier Gold -> Silver (Seoul90 has no Guide category). Not yet committed.
- 2026-11-19 — [change] Re-exported guide.json (72, was 71): adds Seoul90 Korean Restaurant (Top Picks + Amazing Value, Still Cooking; 5 dishes: 2 Bronze, 3 Gold). Not yet committed.
- 2026-11-19 — [change] Added snack export: data/snacks.json now published (empty [] for now — no snack has a Guide category and none is discontinued Gold).
- 2026-11-19 — [change] Re-exported snacks.json from Postgres: still [] (no snack has a Guide category and none are discontinued Gold); restaurant guide unchanged. Not committed.
- 2026-11-19 — [change] Draft HamilinGuide/snacks/index.html + Snacks nav pill (index, about, snacks) + snack CSS appended to styles.css; reads ../data/snacks.json (currently [] — no snack has a Guide category). Not committed.
- 2026-11-19 — [change] Re-exported Guide data after snack dietary-tag updates; guide.json and snacks.json ([]) unchanged.
- 2026-11-19 — [change] AGENTS.md: added the 'Pre-push visual check' standing rule (all pages at phone/tablet/laptop/desktop sizes before any push) + CLAUDE.md pointer. Not committed.
- 2026-11-19 — [change] Re-exported all five JSON files from Postgres: data/snacks.json now holds the 7 Gold snacks (derived Top Picks; Sainsbury's Bourbon also Amazing Value), previously empty; guide.json unchanged. Not committed.
- 2026-11-19 — [change] Re-exported snacks.json: new Worth a Try category (2 Silver snacks added, 9 total) and 'Most shops' is now exclusive in retailers.
- 2026-11-21 — [change] Re-exported all five exports after adding Pure (restaurants 555, awards 851); guide.json (72) and snacks.json (9) unchanged as Pure has no Guide category. Not committed.
- 2026-11-21 — [change] Re-exported all five exports after Shayona Restaurant visit (restaurants 555, awards 852); guide.json (72) and snacks.json (9) unchanged as Shayona has no Guide category change. Not committed.
- 2026-11-21 — [change] Guide Snacks icons updated: chocolate, candy, paper-bag (crisps, stopgap), cookie; Tabler 3.44.0. Not committed.
- 2026-11-21 — [change] Re-exported Guide snacks.json (44 snacks: 22 top picks, 21 worth a try, 1 gone but not forgotten, plus Sainsbury's Bourbon also amazing value); guide.json unchanged. Not committed.
- 2026-11-21 — [change] Pre-push visual check passed (all pages, 7 sizes, no overflow/console errors); committing + pushing on feature/snacks-and-nov-restaurant-update.
- 2026-11-28 — [change] Re-exported guide.json (72, unchanged count): Popeyes Louisiana Chicken (Wembley) gains dish Classic Tenders (Silver); Guide snacks.json unchanged (44). Not committed.
- 2026-12-05 — [change] Re-exported guide.json (72, unchanged count): Nando's Canary Wharf - Cabot Place gains dishes Garlic Bread (Gold), Boneless Platter and Butterfly Chicken (Silver), Boneless Chicken Thighs (Bronze); Guide snacks.json unchanged (44). Not committed.
- 2026-12-05 — [change] Re-exported all data after adding 6 Venchi snacks (new snack type Spreads, new shop Venchi): Guide snacks.json 49, was 44 (+3 Gold Venchi as Top Picks, +2 Silver as Worth a Try); guide.json (72) unchanged since today's earlier export. Not committed.
- 2026-12-05 — [change] Pre-push check (data-only change) passed: affected pages at 375x812, 768x1024 and 1440x900, no horizontal page scroll, no overflowing elements, data loads, no console errors. Committing + pushing on feature/dec-visits-and-venchi.
- 2026-12-11 — [todo] Reorder Guide sections (Hamish): Amazing Value, then Worth a Try, then Gone But Not Forgotten (Deprecated), then All. Today's order puts Worth a Try and Gone But Not Forgotten above Amazing Value, on both index.html and snacks/index.html (HTML section order plus the SECTIONS array). Confirm with Hamish whether the snacks page changes too. Not started.
- 2026-12-11 — [change] About page: added an EatClub referral link (https://links.eatclub.com.au/5bEj6vJ987b, label 'Join EatClub with my referral link', rel sponsored) under the Buy me a gelato link, new .support-link-block class in styles.css. Hamish's request; label wording is a placeholder he can change. Not committed.
- 2026-12-11 — [change] About page referral label now 'Get £10 EatClub credit with my referral link' with id=eatclub (Hamish: referral gives £10 credit). Guide comment renderer (index.html inlineMarkdown) now supports [text](/same-site-path) links only, so Ichigo Ichie's comment can link to /about/#eatclub. Ichigo Ichie comment still to be previewed and approved by Hamish: EatClub offer was 30-40% off. Not committed.
- 2026-12-11 — [change] guide.json now 82 restaurants (was 72): +Ichigo Ichie (Amazing Value, Worth a Try), +Beehive Cafe (Top Picks, Amazing Value), +8 Worth a Try (Potato Project, Green Affair, Fora, Keep Chaating, 888 Taste Show, Aunt Bonnies Jerk Pit, Dishoom Canary Wharf, Masala Zone Piccadilly Circus). Sections reordered (Top Picks, Gelato Guru, Amazing Value, Worth a Try, Gone But Not Forgotten, All; Snacks page same). Comment links styled in accent red. Pre-push visual check still to do. Not committed.
- 2026-12-11 — [change] Pre-push check passed: /, /about/, /snacks/ at 360x740, 375x812, 768x1024, 1024x768, 1280x800, 1440x900, 1920x1080; no horizontal page scroll, no overflowing elements, card modals fit the viewport, section order correct on both pages, EatClub link shows block-level on About, no console errors, screenshots looked at (768, 1440). Observation: the 8 new Worth a Try cards and Beehive Cafe show the standard 'placeholder text' comment until Hamish writes comments. Committing + pushing on request.
- 2026-12-23 — [change] guide.json now 83 restaurants (was 82): Shezan, Knightsbridge added to Worth a Try (10 places) with Hamish's comment and the EatClub referral link. Snacks unchanged. Not committed.
- 2026-12-23 — [change] Pre-push check passed (data-only change): / at 375x812, 768x1024, 1440x900 with Shezan's card open on phone; no horizontal page scroll, pop-up fits, 10 Worth a Try places, no console errors, screenshots looked at. Committing + pushing on feature/shezan-and-kebabish.
- 2026-12-26 — [change] Re-exported: snacks.json 51 (was 49, + Kinder Bueno Chocolate Eggs, Lindt Snowdrops, both Top Picks); Manteigaria's card gains its map link in guide.json. Not committed.
- 2026-12-26 — [change] Pre-push check passed (data-only change) at 375x812, 768x1024, 1440x900; no horizontal page scroll, no overflow, new entries present, no console errors, screenshots looked at. Pages: /, /snacks/, with the changed cards open. Committing + pushing on feature/christmas-snacks-and-visits.
- 2026-12-28 — [change] guide.json 84 restaurants (was 83): Tofu Vegan Charlotte Street added to Top Picks; Gayatri Sweet Mart's card gains 13 dishes. Not committed.
- 2026-12-28 — [change] Pre-push check passed (data-only change) at 375x812, 768x1024, 1440x900; no horizontal page scroll, no overflow, new entries present, no console errors, screenshots looked at. Pages: / with the Gayatri card (20 dishes, scrolls inside, close button and last link reachable) and Tofu Vegan card open. Committing + pushing on feature/gayatri-sweets-tofu-vegan.
