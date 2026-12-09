---
name: site-audit
description: Presales website audit for the sales team. Finds the most significant performance, bug, UI/UX, accessibility, technical-SEO and missing-feature issues on a public site, backs each with proof, and delivers a short report as a Google Doc. Use whenever the user gives a domain or URL to audit or review for sales, mentions a sales or presales audit, or asks what is wrong with a prospect's website.
effort: xhigh
---

# Site audit for sales

The sales team brings this report to calls with the site's owner, a **prospect**, who usually knows their own niche better than we do. Each finding has to hold up in front of them: a specific page, visible **proof**, a business reason to care and a fix an expert would recommend today. A finding without proof stays out of the report, and so does advice the prospect could dismiss as generic, outdated or wrong for their business.

**Input:** a domain or URL, optionally with pages or areas to focus on.
**Output:** a Google Doc in English (in Ukrainian for a Ukrainian shop, see `lang` under "findings.json") with up to 15 strong findings and a short "Minor fixes" list (plus up to 5 "Ideas for growth" when the user asks for them in Step 8), plus a status line for the team's tracking sheet.

## Roles

Every call re-sends the whole context, so what a session costs is its number of calls times its context size. That is why the browser work runs in short subagents, each with a small context of its own, and why the main session makes few calls.

- **You, the main session:** run the scripts, start the subagents, judge and select the findings, check every proof, write `findings.json`, build the report, get the user's approval and upload it.
- **Walker** (`site-audit-walker`): walks one part of the site on desktop and mobile and appends raw observations to `walk.md`. Four Walkers run one after another, one per part; the fourth walks shopper missions written for this shop.
- **Prover** (`site-audit-prover`): confirms each chosen finding in the browser and saves its proof screenshot.
- **Reviewer** (`site-audit-reviewer`, Opus at max effort, no browser): the last filter and the ranker. It drops only what a prospect's developer would dismiss in one sentence, moves small items to `minor` and non-defects to the idea leads, and ranks what stays, so the report opens with the strongest. It does not rewrite. Its context is small, so the high effort costs little.

Their definitions are in the plugin's `agents/` folder, two levels above this skill (`<skill>/../../agents/`). A definition sets the model, the effort, a turn limit and the instructions, so your prompt carries only the details of this run. Use the agent type exactly as the Agent tool lists it: installed as a plugin, the types carry the plugin's prefix (`site-audit:site-audit-walker`); linked locally, they do not (`site-audit-walker`).

If no such type is listed, use `subagent_type: "general-purpose"` with the definition's model (`sonnet` for the Walker and the Prover, `opus` for the Reviewer), and begin the prompt with "Read <skill>/../../agents/<name>.md and follow it."

Run subagents one at a time, since there is one Chrome, and stay out of Chrome while one works.

## Tools

| Tool | Use it for |
|---|---|
| Claude in Chrome (`mcp__claude-in-chrome__*`) | The browser: navigate, click, hover, `read_console_messages`, `read_network_requests`, `javascript_tool`, `computer` screenshots (`save_to_disk`, `scale`) |
| `scripts/psi.py` | PageSpeed Insights: mobile and desktop, all Lighthouse categories, real-user CrUX data, and delivery basics (font and image formats, weights, compression, protocol). Each page runs 3 times and the median run is kept, since lab results vary. Accessibility, best-practices and SEO audits are detailed once per run; `--from <json> --full` re-reads a saved run with every detail. API key from `PSI_API_KEY` or `~/.config/site-audit/config.json` |
| `scripts/http_checks.py` | Host redirects, 404 status, the served format of the images on the home, category and product pages, robots.txt, whether ad and social parameters (utm, gclid, fbclid…) bypass the page cache, the `/magento_version` endpoint, the uncompressed HTML size of the home, category and product pages against Googlebot's 2 MB limit, and with `--pages` the cached and uncached server response of the category and product, with a cache verdict for each. Use it instead of timing pages with curl |
| `scripts/seo_crawl.py` | A sample of the sitemap (60 pages by default, `--limit` to change): broken and redirecting URLs, noindex, canonical, titles, descriptions, H1, thin and leftover pages |
| `scripts/build_report.py` | Checks `findings.json` against the acceptance criteria, builds the `.docx`, prints the Drive upload arguments |
| `references/browser.md` | The desktop and mobile tabs, platform fingerprints, tool quirks. For you, the Walkers and the Prover |
| `references/checklist.md` | What to check on each page type. For the Walkers |
| `references/judging.md` | Performance causes, measurements, "Not findings" and recommendations to avoid. For you, in Step 4 |
| `references/sources.md` | Sources already checked for `text` and `evidence`. For you, in Step 4 |
| `../../agents/site-audit-*.md` | The Walker, the Prover and the Reviewer |

Run the scripts by their path inside this skill's folder (`<skill>` below). Read each reference only in the step that names it.

## Custom rules

Users adapt the audit with their own rules, kept outside the plugin so that updates never overwrite them:
- `site-audit.custom.md` in the current working folder (shared by everyone who audits from it);
- `~/.config/site-audit/custom.md` (the user's own).

Read both at the start of Step 1 when they exist; `<skill>/templates/custom.md` shows their format. They take priority over this file and the references, and the working-folder file wins over the user's. The ground rules on orders, payment, passwords and forms below can never be changed by them. Write the rules in force into `notes.md` under "Custom rules", and pass each agent the ones that concern it in a `Custom rules:` line of its prompt. Give the Reviewer the paths of both files.

## Ground rules

These bind you and both subagents; the agent definitions repeat them.

- **Clean session.** Run the audit in a fresh incognito window, where the Claude extension is allowed. Incognito windows share one session until all of them are closed, so each audit starts after every incognito window was closed. The session is clean when the cart is empty, no "recently viewed" block shows, and cookie or first-visit popups appear.
- **Guest, up to the order.** Search, filter, sort, pick options and add to cart freely. In checkout, fill in what a real customer of the audited store would, so that shipping and payment methods appear: the store's main country, a valid postcode, city and street from a big city there, the name "Test Audit", the email `audit-test@example.com` (a reserved domain, so no one receives mail), and a phone number in the country's format. Never place the order: do not press the final "Place order", "Pay" or "Buy now" button or an express payment button (Apple Pay, Google Pay, PayPal and the like), enter no card or payment details, and enter no password, since one creates an account. Leave terms and consent checkboxes unticked, since ticking one accepts terms; prove a blocked button through its `disabled` attribute. Accounts, newsletter and contact forms stay unsubmitted.
- **The shopper's path.** Move through the shop by clicking, as a shopper does. Type a URL only for the start pages Step 1 chose and for the 404 test. Reach the cart through the mini-cart or the cart icon, and checkout only through the cart's main "Proceed to Checkout" button; never type `/checkout/` or `/cart/`. Many shops send that button to a one-step checkout at another URL, or to a sign-in popup when guest checkout is off; whatever it opens is the shop's checkout. Record the URL it leads to.
- **The audited store.** Every agent works in the one store chosen in Step 1, with its country selected wherever the site asks.
- **Proof.** Observe any behaviour (motion, timing, a broken state) twice before recording it. In `text`, quote numbers only from your own measurements or from a named source with its link (Step 4, "Sources").
- **Time-dependent UI.** For chat, opening hours and promotions, note the site's local time; a finding that depends on it gets a `caveat`, so sales re-check it before the call.
- Requests failing with `net::ERR_BLOCKED_BY_CLIENT` come from the local browser, not the site.

## Token economy

- **Few calls in the main session.** While a subagent or a script works, end your turn and wait for its notification instead of running checks of your own. A lead that needs a closer look goes into `notes.md` under "To check". If its finding is selected, the Prover checks it.
- **The ledger.** `audits/<domain>/notes.md` holds every verified fact (number, URL, device, proof file), written the moment it is verified. After a context compaction, read `notes.md` and `walk.md`, never the transcript.
- **No whole files.** Cap tool output with `head`, `sed -n` and `--items`, and read `walk.md` one part at a time.
- **findings.json once.** Write it once, then change it only with Edit, never by rewriting the whole file.
- **Cheap browser checks.** In your own browser checks, take `scale: 0.5` screenshots, and use DOM queries wherever they answer the question.
- **Short progress.** Report progress in one line per step.
- **Scratch files** go to `audits/<domain>/tmp/`.

## Workflow

### 1. Prepare

Create `audits/<domain>/` in the current directory with `psi/`, `data/`, `shots/`, `walk/`, `tmp/` and an empty `notes.md`. Read `references/browser.md`.

Open the home page in a tab of the incognito window and confirm the session is clean; if it is not, ask the user to close all incognito windows and open a new one. Look for several stores: a country or language popup on the first visit, a store switcher, or hreflang links to other domains or subdomains (.com, .co.uk, .nl). A default domain is often only a fallback for "other countries", with fewer reviews, other contacts and other settings, so auditing it produces false findings.

Then, in one question, ask the user to turn on the device emulation in a second tab (browser.md, "Desktop and mobile tabs"); when the site has several stores, ask in the same question which one to audit, listing the ones you found. Check the width of both tabs, and open the chosen store in both, with its country picked in the popup.

If the site does not load for a customer (DNS failure, 5xx, endless bot challenge, password page, geo-block), retry once. Then stop and report `Status: Cannot audit · Reason: <what happened>` with the status code or a screenshot.

Identify the platform and theme (browser.md, "Platform fingerprints"). Write it into `notes.md` together with the chosen store (domain and country), both tab ids and the site's local time. From here on, `<domain>` means the chosen store's domain, and the scripts and agents use it.

**Missions.** From the home page, the menu and the season, write 4–6 shopper missions for this shop into `notes.md` under "Missions". A mission is a concrete goal a real customer of this store has, with a budget, a person or a deadline where it fits, and it runs into the places where shops break: several products, a delivery choice, an item that is out of stock, a gift, a question before buying. For a toy shop: "a gift for a 5-year-old girl under 1000 UAH, delivered to Kyiv before New Year"; "LEGO, a scooter and a doll in one order, the scooter picked up in a store"; "the scooter I want is out of stock: what now?"; "before paying, find out what delivery costs and how to return a toy"; "buy a gift card"; "find the nearest store and call it from my phone". Note also the URLs of the delivery, returns and FAQ pages, gift cards and store locator, when the site has them.

**Done when** the chosen store's home page renders in a clean incognito session in both tabs, and `notes.md` holds the store, the platform, the tab ids, the local time and the missions; or the site is reported as unauditable with a reason.

### 2. Measure

Pick three URLs: the home page, a category with many products, a product page. Start the three scripts as three separate Bash calls in one reply, each with `run_in_background: true`, then end your turn. The harness tracks these and notifies you as each one exits, with the path to its output. Never start them with `nohup` or `&`, which the harness cannot track, and never write a wait loop (`pgrep -f`, `sleep`): `pgrep -f psi.py` also matches the loop's own command line, so the loop never ends.

    python3 <skill>/scripts/psi.py <home> <category> <product> --out audits/<domain>/psi
    python3 <skill>/scripts/http_checks.py <domain> --pages <category> <product> --out audits/<domain>/data
    python3 <skill>/scripts/seo_crawl.py <domain> --out audits/<domain>/data

As each script finishes, read its summary in parts and copy the facts worth keeping into `notes.md`. Start the first Walker (Step 3) once `psi.py` and `http_checks.py` have finished, so that their leads go into its prompt.

Mobile results matter most. Treat each number as a lead: a poor LCP becomes a finding once you can name the element and the cause (a 900 KB hero image, a render-blocking third-party script). When field data (CrUX) exists, quote it next to the lab value: it is what real customers experience.

**Done when** all three scripts have finished (or their failure is recorded) and their key facts are in `notes.md`.

### 3. Walk (four Walkers)

Walk the site in four parts, one Walker each, one after another:

1. Home, header and menu, footer and links, and the shop's promises: every claim about shipping, delivery times, returns, discounts and stock, from the header bar, banners, footer and the delivery, returns and FAQ pages
2. Search and category
3. Product, cart, checkout up to the order (with test data), 404, account and contact pages (look only), with the cart stress test, and the promises of part 1 checked in the cart and checkout
4. Missions: the missions from `notes.md`, each walked from the home page as a shopper would, mostly on mobile, and the pages they lead to that parts 1–3 did not cover (out-of-stock products, gift cards, store locator, empty search results)

Each part covers desktop and mobile. Start each Walker with `subagent_type: "site-audit-walker"` and a prompt in this shape:

    Skill folder: <skill>
    Audit folder: <absolute path of audits/<domain>>
    Site: <domain>: <what it sells, the platform, anything a guest sees differently, such as hidden prices>
    Store: <the chosen store and the country to pick wherever the site asks>
    Part <N> of 4: <its page types>
    Tabs: desktop <id>, mobile <id> (<DevTools emulation of a named phone, or the frame from browser.md>)
    Pages: <the URLs for this part>
    Search terms (part 2): <in the store's own language and script, taken from its category names and product titles: a product type it sells, a customer's word for a need it serves, a common misspelling in that language, one request in a shopper's own words>
    Promises (part 3): <the promise lines of part 1, copied from walk.md>
    Missions (part 4): <the missions from notes.md, one per line>
    Leads: <facts from the scripts about these pages, such as the LCP element and LCP note on mobile, console errors, layout-shift culprits, a slow page>
    Site time zone: <zone>
    Custom rules: <the custom rules about walking and checks, or "none">

When a Walker returns, read only its part of `walk.md` (`sed -n` from its heading), then start the next part. A Walker that stopped at its turn limit leaves its part unfinished. Either continue it once with SendMessage, or add what is left to the next part's prompt.

**Done when** `walk.md` holds all four parts: parts 1–3 with entries for their page types on desktop and mobile, part 4 with a result for every mission.

### 4. Select the findings

Read `references/judging.md` and `references/sources.md`. Then, from `notes.md`, `walk.md` and the script summaries, **collect wide**: every candidate that is true goes in, up to 20 findings and 12 minor items. You filter only for truth here (test artifacts, normal platform behaviour, claims the data does not support); weighing and cutting is the Reviewer's job in Step 7, which keeps the best 15 findings and 8 minor items. So when unsure whether something is big enough, put it in and let the Reviewer rank it. The strongest findings are problems a prospect can see for themselves in ten seconds, so sales can show them live: broken flows, promises the site breaks (sources: judging.md, "Promises and transparency"), and measured problems with a named cause.

**Never invent.** A generic or unconfirmed item never fills a slot: when the site is genuinely clean, the report has fewer findings and says why in `summary`; Step 8 then offers the ideas. An item that is real but too small for a finding of its own goes to `minor`: one or two sentences each. UX, UI and FEATURE items need a screenshot there too, so give each one to the Prover in Step 5. Give each main finding an `impact` of High, Medium or Low for the overview table: High costs sales or rankings now, Medium is clear friction, Low is worth fixing but not urgent.

- **One root cause per finding.** Observations that share one fix become one finding; different fixes make separate findings, so a recommendation listing unrelated fixes is several findings.
- **Performance:** one finding per cause, each with its own measurement (judging.md, "Performance causes"). The scripts make speed problems easy to prove, so they crowd out what shoppers meet; a report rarely needs more than three, and the rest go to `minor`.
- **A test artifact is not a finding.** For each candidate ask: would a real customer of this store, who did everything right, run into it? A problem that may come from how we tested is not a finding until the Prover confirms it under real conditions: the wrong store or country, a skipped field, a missing postcode, one scroll position, one moment in time. Give it a `verify:` note naming the condition.
- **Normal platform behaviour is not a finding.** Check each candidate against "Not findings" in judging.md. A prospect's developer will dismiss these, and with them the rest of the report.
- **A business decision is not a defect.** The prospect's team chose these, and reporting them looks naive, so leave the choice itself out entirely, not even in `minor`: account-only checkout or required registration fields, prices only for logged-in customers, a minimum order, limited shipping regions, the carriers and the shipping prices, the set of payment methods, trial subscriptions or welcome offers added to the cart, and a chat greeting that opens by itself. For payments, recommend only express buttons (judging.md, "Express payments"), never one specific missing method. **What the shop hides or breaks is not a decision:** a shipping cost or free-shipping threshold a shopper cannot find before checkout, return rules that appear only late, a promise the checkout does not keep. Those are findings (judging.md, "Promises and transparency").
- **The customer's journey carries the finding:** what a shopper does and sees ("Proceed to Checkout" opens a sign-in popup). Typed URLs, curl and page config explain the cause; they belong in `evidence`. A problem reached only by a typed URL is not a finding (judging.md, "Not findings").
- **Advice an expert would give today.** Check each recommendation against "Recommendations to avoid" in judging.md, and leave out any technique you are not sure is still current.
- **Fixes that scale.** When the fix means manual work across many items (product descriptions, alt texts, meta tags, translations), say how to do it at scale, such as AI-written drafts from the product data with a human review.
- **Features** need a reason on this site: competitors or marketplaces offer it, reviews or customer questions ask for it, or the catalogue clearly calls for it. Two at most.
- **Idea leads:** ways to sell more that are not defects, each starting from something seen on this site (a gift search that returns random products, bestsellers without reviews, no order deadline before a holiday). They stay out of `findings.json`: list them in `notes.md` under "## Idea leads", one line each with the page, for the optional ideas pass in Step 8. Generic advice that fits any shop stays out.
- **Sources.** When `references/sources.md` covers a claim, quote it from there. Otherwise find a source with WebSearch, confirm the wording with WebFetch on the page itself, and add it to sources.md with the date.

Order the list by what a shop owner would fix first: broken flows and broken promises, then what costs sales every day (friction in search, product, cart and checkout; slow pages with a named cause), then SEO, accessibility and operations, with features last. Open with a finding the prospect cannot argue with and can see in ten seconds.

Write the findings into `audits/<domain>/findings.json` (format below) with one Write, leaving `screenshots` empty; from now on, change the file only with Edit. A finding built on a `check:` line, or on something seen only once, gets a `verify:` note in the Prover's list.

The list is now frozen: a new lead goes to `notes.md` under "Later" and stays out of this report.

**Done when** `findings.json` holds up to 20 candidate findings in that order (fewer than 10 with the reason in `summary`), each with its `impact`, `where`, `devices`, `text`, `fix` and any measurement, steps or error, and the smaller items are in `minor`.

### 5. Proof (Prover)

Start the Prover with `subagent_type: "site-audit-prover"` and a prompt in this shape:

    Skill folder: <skill>
    Audit folder: <absolute path of audits/<domain>>
    Store: <the chosen store and its country>
    Custom rules: <the custom rules about proof, or "none">
    Tabs: desktop <id>, mobile <id> (<how the mobile tab works>)
    Findings, one per line:
    <NN> — <title> — <URL> — <desktop|mobile> — show: <the state that must be on screen> — highlight: <element or CSS selector> — verify: <what to confirm first, when needed>
    Minor items to shoot, one per line (UX, UI and FEATURE only; omit the block when there are none):
    m<N> — <text> — <URL> — <desktop|mobile> — show: <state> — highlight: <element>

With more than 10 findings, start the Prover twice, one after the other, so that neither runs out of turns: findings 01–10 in the first run, the rest and the minor items in the second.

When it returns, open every screenshot: the problem must be visible and match the finding.
- **Failed shots:** send them back to the Prover once more with SendMessage, then drop what still fails.
- **Not reproduced:** a finding the Prover could not reproduce leaves the report, unless a measurement or the exact error text proves it.

Add the files to `screenshots` in `findings.json`, and each minor item's file to its `screenshot`. A UX, UI or FEATURE minor item the Prover could not reproduce or shoot leaves the report.

UX, UI and FEATURE findings and minor items always need a screenshot; `build_report.py` refuses them without one. For a missing feature, the screenshot shows the place on this shop where it would be, such as the area under "Add to cart" without express buttons. For performance, console and SEO findings, the measurement, the exact error text or the script output is the proof; add a screenshot when it makes the point faster.

**Done when** every finding has proof you have looked at yourself.

### 6. Build the report

    python3 <skill>/scripts/build_report.py audits/<domain>/findings.json

The script checks the findings against the team's acceptance criteria. Fix every problem it lists and run it again.

**Done when** it prints `Report:` and the upload arguments.

### 7. Senior review (Reviewer)

Start the Reviewer with `subagent_type: "site-audit-reviewer"` and this prompt:

    Skill folder: <skill>
    Audit folder: <absolute path of audits/<domain>>
    Custom rules: <the paths of the custom rule files that exist, or "none">

While it works, end your turn and wait. If it stops at its turn limit without `review.md`, ask it once with SendMessage to write `review.md` now from what it has, with a verdict for every finding. Then read `review.md`:
- Apply every `drop` and `minor` verdict to `findings.json` with Edit. A finding moved to `minor` gets a short `title` and one or two sentences of `text`, and keeps its first screenshot as `screenshot`. A finding with the `idea` verdict leaves `findings.json` and goes to "## Idea leads" in `notes.md`. Apply the verdicts on the minor items too.
- Reorder the findings as the Reviewer's ranking says. When more than 15 stay, the lowest-ranked go to `minor`; past 8 minor items, the lowest-ranked leave the report.
- Keep the titles of the dropped findings for Step 8.

Rebuild the report.

**Done when** every verdict is applied and the report is rebuilt.

### 8. Review with the user

The Drive connector cannot change a Google Doc once it exists, so every correction happens here, on the local file.

1. Give the user the path to the `.docx` and the findings, one line each: number, category, impact, title, page. Add the `minor` items in one line each, and one line "Reviewer dropped: <titles>", so the user can bring one back.
2. **Offer the ideas pass** when the report has fewer than 6 findings and `notes.md` has idea leads: say how many leads there are, name the three strongest in a few words, and ask whether to add an "Ideas for growth" section. With 6 or more findings, mention only the number of leads in one line. The person running the audit decides; never run the pass unasked.
3. Wait for their answer.
4. Apply each change they ask for to `findings.json` with Edit, rebuild, and show the list again. When they ask for ideas, run the ideas pass below first.

**Ideas pass** (only when the user asks):
- From "## Idea leads" in `notes.md` and the observations in `walk.md`, pick up to 5 ideas that start from something seen on this site and would not fit any shop. Write them to `ideas` in `findings.json` with Edit (format below), strongest first.
- Ideas that a picture of this shop makes clearer go to the Prover in one short run, with the usual prompt and this block instead of findings:

      Ideas to shoot, one per line:
      i<N> — <text> — <URL> — <desktop|mobile> — show: <state> — highlight: <element>

  Open each shot, add it as the idea's `screenshot`, and leave out a shot that does not show the point. Then rebuild and show the list again.

A run with no one to ask stops here with `Status: Awaiting approval · Report: <local path> · Findings: <N>`.

**Done when** the user has approved the report in chat.

### 9. Upload and hand over

Once the user has approved, call the Google Drive connector's `create_file` with exactly the arguments the last build printed. The `sha256:` reference uploads the local file once the user approves the call, and Drive converts the `.docx` into a Google Doc. Then read the new doc back (`read_file_content`) and check that every finding made it.

Reply with:
- the doc as a link;
- the number of findings;
- the top three, one line each;
- the findings with a caveat, which sales re-check before the call;
- the line for the sheet: `Status: Done · Report: <link> · Findings: <N>`

**Done when** the Google Doc exists with all findings and the user has its link.

## findings.json

```json
{
  "site": "example.com",
  "date": "2026-11-16",
  "platform": "Magento 2.4 with a Luma-based theme",
  "scope": "Home, category, product, search, cart, checkout (guest), 404; desktop 1440 px and mobile 390 px",
  "tools": "PageSpeed Insights (Lighthouse 13), Chrome DevTools console and network",
  "summary": "Optional: one or two sentences naming the biggest themes.",
  "findings": [
    {
      "category": "BUG",
      "title": "Size filter empties the shoe category",
      "impact": "High",
      "where": "Men's shoes",
      "where_url": "https://example.com/men/shoes",
      "devices": "Desktop and mobile",
      "text": "Choosing size 42 shows 'No products found', although the list had 12 shoes in size 42. Shoppers who filter are ready to buy, and an empty page sends them to a competitor.",
      "fix": "Fix the filter script error and cover combined filters with a test.",
      "steps": ["Open Men's shoes from the menu", "Select size 42 in the Size filter", "The grid shows 'No products found'"],
      "error": "Uncaught TypeError: Cannot read properties of undefined (reading 'items') at filters.js:118",
      "screenshots": ["shots/01-size-filter.png"]
    },
    {
      "category": "PERFORMANCE",
      "title": "Hero banner delays the first screen on phones",
      "impact": "Medium",
      "where": "Home page",
      "where_url": "https://example.com/",
      "devices": "Mobile",
      "text": "Phone shoppers look at an empty screen for 4 seconds before the first offer appears; Google rates over 2.5 s as needing improvement. The banner is a 1.4 MB JPEG that the page loads late on purpose.",
      "fix": "Serve the banner as a responsive WebP of about 150 KB and load it first, without lazy-loading.",
      "measurement": {"metric": "LCP", "value": "4.1 s field p75, 6.2 s lab", "page": "https://example.com/", "device": "mobile", "tool": "PageSpeed Insights", "date": "2026-11-16"},
      "evidence": ["LCP element: hero-1.jpg, 1.4 MB, loading=lazy, no fetchpriority"]
    }
  ],
  "ideas": [
    {"title": "Help shoppers pick a gift", "text": "The search 'gift for a 5-year-old girl' starts with a selfie stick and a fan. A gift finder by age, gender and budget would answer the most common December question.", "screenshot": "shots/i1-gift-search.png"}
  ],
  "minor": [
    {"category": "UI", "title": "Russian word on Ukrainian pages", "text": "The breadcrumb reads 'Главная' on the contacts, delivery and warranty pages.", "screenshot": "shots/m1-breadcrumb.png"}
  ],
  "psi": ["psi/example-com-mobile.json", "psi/example-com-desktop.json"]
}
```

The report: a header with the site, the date and the count by priority; a table of the findings (number, title linked to the finding, priority); each finding as title, priority, "Where" with its link and devices, one paragraph, "How to fix" and the screenshots, with the proof in small grey text under "For the developer"; then "Ideas for growth", "Minor fixes", "About this audit" (`platform`, `scope`, `tools`) and "Performance data".

Rules the script enforces:
- `lang` (optional, top level): `"uk"` for a Ukrainian shop: the audited store's pages are in Ukrainian (`<html lang="uk…">`), or the shop sells in Ukraine (.ua domain, prices in ₴) and has a Ukrainian version. Then write every text field in Ukrainian: `summary`, `title`, `where`, `devices`, `text`, `fix`, `caveat`, `steps`, `evidence`, `measurement` values, the ideas and the minor items. Keep URLs, code, error text, metric names (LCP, INP) and product names as they are. The script prints the labels, priorities and the "Performance data" section in Ukrainian. Leave `lang` out for every other shop; the report is then in English. Only the report changes language: chat with the user follows the user, and the status line stays as it is.
- `category` is one of PERFORMANCE, BUG, UX, UI, ACCESSIBILITY, SEO, FEATURE, DEVOPS. It sets the rules below and the order; the report does not print it.
- Every finding has `category`, `title`, `impact` (High, Medium or Low), `where`, `text`, `fix` and at least one proof field: `screenshots`, `measurement`, `steps`, `error` or `evidence` (a list of extra proof lines, such as a request URL with its status code). `where_url` and `devices` are optional but expected.
- PERFORMANCE findings carry a `measurement` with `metric`, `value`, `page`, `device` and `tool`.
- BUG findings carry `steps` to reproduce or the exact `error` text.
- UX, UI and FEATURE findings carry at least one screenshot.
- `psi` (top level): the saved `psi.py` JSON files of the three pages, home, category and product, as paths relative to the audit folder (`psi/<page>-mobile.json`, `psi/<page>-desktop.json`). The report ends with a "Performance data" section built from them: real-user Core Web Vitals and the lab results, with links to run PageSpeed Insights again. Quote performance numbers in findings from these same files, so the findings and the table agree.
- `example` (optional, in a finding, an idea or a minor item): a picture of how the feature looks on another shop, shown under the screenshots with the caption "Example from another shop". Copy it from `<skill>/templates/examples/` into `shots/` and give its path, such as `"example": "shots/express-buttons.png"`. judging.md says which item uses which file.
- `ideas` (optional, top level): up to 5 items, each `{"title", "text"}` with an optional `screenshot` and `example`, shown under "Ideas for growth". Added only by the ideas pass in Step 8, at the user's request. An idea is a way to sell more that starts from something seen on this site, such as a search that fails for gift queries or product pages without reviews; never generic advice that fits any shop.
- `minor` (optional, top level): up to 8 items, each `{"category", "title", "text"}`: a short title of a few words and one or two sentences, plus `"screenshot": "shots/m<N>-<name>.png"`, required for UX, UI and FEATURE items, and an optional `example`. The report shows them under "Minor fixes".
- `caveat` (optional): for a finding that depends on the time of day or a campaign, worded so the prospect can read it too, such as "Seen at 03:20 site time; during business hours the bar may not show." The report shows it as a note.
- Files written before 1.3.0 with `observed`, `why` and `recommendation` still build: the script joins `observed` and `why` into `text` and uses `recommendation` as `fix`.

Writing each finding, for a salesperson who reads it once, quickly, before a call, and for the prospect who may read it next. Tell what a shopper does and sees, and what it costs the shop.
- `title`: the problem as the shopper meets it, in under 10 plain words ("The 'Notify me' window has no button").
- `where`: the page or scenario in plain words ("Scooter that is out of stock", "Checkout with pickup chosen"), with its URL in `where_url`. `devices`: "Desktop and mobile", "Mobile" or "Desktop".
- `text`: one paragraph, two or three sentences, about 300 characters: what the shopper sees, with the one number that shows the size, then the effect on sales, trust or rankings. Explain a niche term once, briefly.
- `fix`: one sentence, about 150 characters: the main fix, named concretely. The prospect's developers work out the rest.
- **Where the rest goes:** tag IDs, file names, thresholds, percentiles, second measurements and request URLs go in `measurement` and `evidence`, which the report prints small under "For the developer". A limitation that changes the conclusion goes in `caveat`; one that does not is left out.
- **Not this:** jargon in `text` (GTM IDs, file names, "p75", WCAG numbers), hedges ("which suggests", "it seems"), several numbers where one makes the point, and lists of every possible cause.

Example: "A cart of three products turned into 2 orders, and into 5 with pickup. Delivery, branch and payment must be picked again for each one, and nothing says why." (`text`) and "Explain the split and apply the first delivery and payment choice to every part." (`fix`).

`build_report.py` warns about fields over these lengths; shorten each one it names.
