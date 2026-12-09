# Judging the findings

For the main session in Step 4. It covers which performance causes make findings, and which advice makes the team look out of date.

## Performance causes

Each cause below is its own finding, with its own measurement and fix. On a typical shop three or four of them apply. Look at the category and product pages as well as the home page.

- **Server response and page cache:** look at field TTFB, and at the page-cache test in `http_checks.py`, which shows the ad and social parameters that bypass the cache.
  - Field TTFB far worse than lab TTFB means real visitors often miss the cache: through ad parameters, cookies, or a cache that empties too often.
  - The home page cached (HIT) while category or product pages never are (`http_checks.py --pages`) usually means one block on those pages is marked uncacheable (`cacheable="false"` in layout XML), which turns off the page cache for the whole page. Name it as the likely cause; we cannot see the layout from outside.
  - Each page line of `--pages` ends with a verdict. A page that is "✗ not cached" or "✗ looks uncached" on a repeat request, with a slow uncached response, is a finding: every shopper waits for the server on that page type. `cf-cache-status: DYNAMIC` alone proves nothing: Cloudflare does not cache HTML by default, and the shop's own cache may sit behind it.

## Platform version

`http_checks.py` reads `/magento_version`, which shows only the major and minor version, such as `Magento/2.4 (Community)`.
- **2.3 or older:** a High finding. Adobe's lifecycle table starts at 2.4.4, so the line gets no security patches, and Magento shops are a common attack target. Recommend the upgrade to a supported 2.4 release; quote the dates from sources.md.
- **2.4:** the patch level is not visible from outside, so never claim the shop is outdated or vulnerable. At most, add one minor item that the sales team can ask which 2.4 release runs and whether the latest security patches are applied, citing the support dates in sources.md.
- **Hidden (404):** nothing to report; hiding it is good practice.
- Never probe for vulnerabilities, admin paths or exploits. The version endpoint is the only check.
- **JavaScript weight and theme:** look at the number of script files, JavaScript execution and main-thread time, and unused JavaScript, plus `lumaBallast` from the Walkers. It is a finding only when real-user INP or LCP is poor and JavaScript is the measured cause; file counts and lab TBT alone are not. Recommend scoped fixes: load only the jQuery UI modules in use, turn off modules the shop does not use (Pay Later, pickers), and load reCAPTCHA only when a shopper starts filling in a form.
- **Render-blocking scripts and styles:** "Render-blocking requests" in the `psi.py` summary gives the measured cost. The script and stylesheet fields of the Walkers' "Page basics" results show what blocks: scripts without `defer` above or inside the content, or no critical CSS. On Luma and Luma-based themes, the render-blocking `styles-m.min.css` with its unused CSS is the same on every such site, so it is never a finding on its own.
  - This cause needs no poor field data: the PSI estimate is its measurement. The field-data condition under "JavaScript weight" does not apply here. With good field LCP and FCP, quote the field values next to the lab ones and set the impact to Medium.
  - **Hyvä:** the theme's own baseline is one `styles.css` and deferred Alpine.js, so extra stylesheets and synchronous scripts in `<head>` or before the content are the shop's own additions, and a strong point for a prospect who chose Hyvä for speed. Name the files and what each is for. It is a finding even when field LCP and INP are good: Medium, with the field values quoted next to the PSI estimate. A Walker's note of many stylesheets or synchronous scripts on a Hyvä page always becomes a candidate in Step 4.
  - **Script preloads:** scripts listed as `<link rel=preload as=script>` download first even when the `<script>` tag sits at the page end or has `defer`. Recommend removing the preloads along with adding `defer`.
  - **Two libraries for one job,** such as Swiper for the hero banner and Page Builder's Glider for the other carousels, or a library loaded synchronously from a public CDN right before the banner: one finding, with the banner's "Element render delay" as the cost. Recommend building the banner with the library the page already loads, or CSS scroll-snap, with the first slide as a plain image with `fetchpriority=high`.
- **Lab LCP far worse than field LCP:** do not dismiss the gap. Find what the LCP element waits for (the "Element render delay" and the scripts above it in the HTML) and report that cause; the field value stays the headline number.
- **Third-party tags:** the "Third parties" line of `psi.py` lists tag managers, chat, reviews and A/B tests. Note what each costs in main-thread time, and which can load later or go. Google Tag Manager served from the shop's own domain (server-side GTM, a Cloudflare tag gateway) counts as first-party in Lighthouse, so "Third parties" understates analytics; look for `gtm.js` or `gtag` on the shop's own host.
- **Heavy embeds for hidden content:** video players, maps or widgets that load for a closed popup or tab. Fix them with click-to-load.
- **Images and the LCP element:**
  - When the LCP element is a popup, a newsletter widget or the cookie banner instead of the banner or product photo, that is the finding: the first thing shoppers wait for is an overlay.
  - **Image formats on every page type:** the "Image formats" lines of `http_checks.py` (home, category, product, with the type the server actually sends) and the "✗ not WebP/AVIF" part of the `psi.py` Images line. JPEG or PNG photos for products, categories or banners are a PERFORMANCE finding when they add up to several hundred KiB on a page or include the LCP image; a few small ones are a `minor` item. Recommend WebP or AVIF from the platform or the CDN (a WebP/AVIF image module, Cloudflare Polish, Fastly Image Optimizer), with `<picture>` and a JPEG fallback when the theme needs it. Never judge by the file extension: a `.jpg` URL is often served as WebP.
  - Check the format and size of the LCP image, `loading=lazy` or a late start on it, a missing `fetchpriority`, and no lazy-loading further down the page.
  - **A lazy first-screen image:** `loading=lazy` on the home banner or the first product gallery image is a finding even with good field LCP, Medium: the browser waits for layout before it fetches the image shoppers look at first. The fix is one attribute: `loading=eager` with `fetchpriority=high` on that image only.
  - The browser finds an LCP image set as a CSS background only after CSS and layout. The "LCP note" of `psi.py` flags this, and Magento Page Builder banners and sliders work this way, with `data-background-images`. The fix is to render it as an `<img>` (or `<picture>` for separate mobile and desktop images) with `fetchpriority=high`, or to preload it per breakpoint (`<link rel=preload as=image media=… fetchpriority=high>`).
  - A long "Element render delay" in the LCP line means the loaded image waits for something else, such as a slider script.
  - **Missing preload** for the home banner or the main product image, when it is the LCP element and PSI shows a "Resource load delay". Quote the delay as the cost.
- **Layout shifts:** the CLS culprits.
- **Fonts:** look for:
  - formats other than WOFF2;
  - many files or weights;
  - files over 100 KiB, which are often not subset;
  - icon fonts instead of SVG;
  - fonts from a third-party host;
  - no preload for the first-screen font.
- **Delivery basics:** the "Basics" block of `psi.py`: text sent without compression, HTTP/1.1, images over 200 KiB, video weight and HTML size.

Problems of one kind (fonts, images, delivery) make one finding together.

Field data (CrUX) is what customers experience. When lab and field disagree (lab LCP 12 s, field 1.1 s), quote the field value and treat the lab number as a lead. Small Lighthouse items, such as a few KiB of cache lifetime or 10 ms of font display, never stand alone as findings.

## Googlebot's 2 MB limit

Googlebot indexes only the first 2 MB of an HTML, JS or CSS file, counted uncompressed (sources.md, "Crawling"). The "HTML weight" lines of `http_checks.py` measure the home, category and product HTML, and the `psi.py` Basics line "✗ Over Googlebot's 2 MB limit" lists any HTML, JS or CSS file past it.
- **HTML over 2 MB (✗):** an SEO finding. High when product items, JSON-LD blocks or many links fall past the limit, which the line counts; Medium when only scripts or the footer do. In `text`, give the uncompressed size and what falls past the limit. Name the cause from the "largest" inline scripts, usually `text/x-magento-init` (swatches and configurable options, a mega menu), and recommend moving that data out of the HTML (loaded on demand) or trimming it. Word it as "Googlebot indexes only the first 2 MB; the last N KiB, with X, fall past it", never "Google cannot see the page": we measure as a guest, and only URL Inspection in the owner's Search Console shows what Google received. Recommend that check in `fix`.
- **A JS or CSS file over 2 MB:** a finding only when the page's content or links are built by that script, as in a PWA or a client-rendered product grid; Luma and Hyvä pages render their content on the server. Otherwise it is one line in the JavaScript performance finding.
- **"⚠ close" or under the limit:** not an SEO finding. A heavy HTML is then only a performance cause.

## Site search

A query that finds nothing, or finds the wrong things first, is normal on any shop and never a finding on its own.
- **One finding for search at most**, built on all the queries the Walker tried: how many found nothing or the wrong products, with two or three examples and the products the shop does sell for them.
- **The recommendation is tuning or an assistant:**
  - tune the search for this catalogue: synonyms and redirects for the missed words (Magento: Marketing → SEO & Search → Search Synonyms and Search Terms), typo tolerance, and the weight of the product name over the description;
  - or add an AI shopping assistant that understands requests in shoppers' own words, such as "a pack for a three-day hike", and leads to matching products.
  - When the shop already runs a search service or an assistant, recommend tuning it; don't suggest a second one.
- **Impact** is Medium at most, unless search is broken: an error, or no result for a product name copied from the catalogue. That is a BUG.
- Quote no figures on how much assistants raise sales unless sources.md has a checked source for them.

## Express payments

Express buttons are a well-proven feature on the team's projects. Recommend them only when they are missing; never when they are there.
- **Missing everywhere:** no express button on the product page, in the cart or in checkout, and no wallet SDK loading (Apple Pay JS, Google Pay, PayPal SDK, or the Stripe, Braintree or Adyen express elements). A FEATURE finding, Medium: shoppers on phones skip typing the address and card. Name the methods the shop's payment provider already offers, when the `sdks` result shows the provider. Screenshot: the product page area under "Add to cart" on mobile; `example`: `express-buttons.png`.
- **Only in checkout:** express buttons in checkout but not on the product page or in the cart. A `minor` item: add them under "Add to cart" and in the cart, so a shopper can buy one product in two taps. Screenshot: the area under "Add to cart"; `example`: `express-buttons.png`.
- **SDK loaded, no button seen:** not a finding; the method may show for other browsers or saved cards.
- **Apple Pay in Chrome:** when Chrome shows other express buttons but no Apple Pay, and `applePayJs` is false, add one `minor` item: since iOS 18, the Apple Pay JS SDK (1.2.0 or higher) lets shoppers in Chrome and other non-Safari browsers pay by scanning a code with their iPhone (sources.md). Say "not offered in Chrome"; we cannot see Safari, where it may already work. Screenshot: the express buttons in Chrome without Apple Pay; `example`: `apple-pay-qr.png`.
- Quote no conversion figures for express payments unless sources.md has a checked source.

## UX and accessibility measurements

The Walkers' measurements (contrast, tap targets, sticky bars, keyboard, labels) are facts with numbers, so they never count as generic advice.

- **On a site with real problems:** they go to `minor`, except a failure on the main path, such as an unreadable "Add to cart" or a menu that cannot be used from the keyboard.
- **On a clean site:** the strongest of them become findings (ACCESSIBILITY or UI), each with its measured value and the WCAG criterion. A short report of measured issues is better than one padded with doubtful ones.
- **Tips on a clean site:** `minor` can hold practical tips for this shop, each tied to something seen or measured on it (a page, an element, a number) and kept to one or two sentences. Generic advice and the "Recommendations to avoid" stay out here too.
- **Sticky bars:** quote the share of the phone screen they take. There is no official limit, so judge it by eye on the screenshot: a bar is a finding when it visibly squeezes the products or covers content.
- **The law in the EU:** the European Accessibility Act covers e-commerce services. Before citing it, check its status under "Not verified" in sources.md.

## Promises and transparency

The strongest findings on a clean-looking site are often the gaps between what the shop says and what it does. The Walkers record the promises (free shipping from X, delivery times, returns, discounts, "in stock") and check them in the cart and checkout.
- **A broken promise** is a finding, usually High: free shipping announced but charged at checkout, a discount that does not apply, delivery times or prices that contradict each other between the product page, the FAQ and checkout, an item shown "in stock" that cannot be bought.
- **Hidden costs and rules:** no shipping cost or threshold anywhere before checkout, return rules or an exchange ban that appear only in the FAQ. A finding, Medium unless the gap is large; extra costs are the top reason for abandoned orders, and an unsatisfying returns policy is named by 13% (Baymard, sources.md "Checkout and conversion").
- **Wrong totals:** a line sum, a struck-through old price or a total that does not add up for a quantity of two or several products. A BUG.

## Not findings

Two kinds. A prospect's developer dismisses the first kind as untrue, and the rest of the report with it; drop these. The second kind is true but weak; it goes to `minor` at most. Each was rejected in a real audit; add new ones as the user rejects them.

### Untrue or normal: drop

- **Filter and sort response time on category pages.** Magento's layered navigation is rarely cached, because the filter combinations are endless, so a 1–2 s response is normal. It counts only when a filter breaks or shows wrong results.
- **Shipping cost quoted only after the address.** A shop needs the country and postcode to quote the exact price. Not having a hint of the cost or the free-shipping threshold anywhere before checkout is a different matter: see "Promises and transparency".
- **A bot challenge served to PageSpeed Insights or our scripts.** It is our measurement problem, not the shoppers'. Mention it only as a data caveat in `summary`.
- **Business decisions,** the shop's own choice and not a defect, so not even `minor`: account-only checkout or required registration fields, prices only for logged-in customers, a minimum order, limited shipping regions, the carriers and the shipping prices, the set of payment methods (recommend only express buttons, see "Express payments"), trial subscriptions or welcome offers added to the cart, and a chat greeting that opens by itself. Hiding a cost or breaking a promise is not a choice: see "Promises and transparency".
- **Sizes that only Lighthouse reports.** Lighthouse can count a file far heavier than Chrome transfers (a 13.7 MiB MP3 that was about 1 MB in DevTools). Quote what Chrome's Network panel or `read_network_requests` shows, or leave the size out.
- **Errors reached by a typed URL or a side path.** A broken or old `/checkout/`, an error page when guest checkout is off, or a stuck spinner that a shopper never meets, because the cart's main button leads to a working one-step checkout or a sign-in popup. Keep a checkout or flow error only when the main button a shopper presses leads to it.
- **"Broken" checkout without the required data.** An error or "no shipping methods" before a valid country and postcode are filled in is how checkout works.
- **Field TTFB as server time.** CrUX TTFB includes DNS, the connection and redirects on the visitor's network. Say "the server takes N s" only from our own timing of an uncached page (`http_checks.py --pages`).
- **Lab-only observations as facts**, such as a script that only Lighthouse saw loading twice. A Walker or the Prover must have seen it too.
- **Search tests in another language or script** than the store's own, such as Latin letters on a Greek store.
- **A fact checked on the first product card only**, such as "the most expensive product". Check it against the whole category, sorted or filtered, before you build a finding on it.
- **Problems of a fallback store.** Missing reviews, other contacts or slower pages on a default "other countries" store are not problems of the store the prospect sells through.

### True but weak: `minor` at most

- **Overlaps seen at one scroll position only**, such as a floating badge that covers a button for a moment while scrolling.
- **One zero-result query** or a thin empty-results page, when search otherwise works; several failed queries make the search finding instead.
- **Copy slips:** a typo, a word in another language, a truncated product name.
- **Legal and consent gaps:** no Impressum or withdrawal notice (Widerrufsbelehrung), tracking cookies set before consent, a cookie banner without a reject button on its first layer, a newsletter box ticked in advance. They are the shop's lawyer's field, not ours, so each is one `minor` item at most: what we saw, and "worth checking with your legal adviser". No fines, warning letters or legal threats in the text, and never a finding, whatever the priority would be.

## Recommendations to avoid

Advice like this makes the team look out of date in front of an expert:

- **JavaScript bundling or merging on Magento** (the built-in option, Magepack or another RequireJS bundler) as the fix for heavy JavaScript. The built-in bundling is known to make pages heavier, and no bundler reduces the code that runs. Recommend the scoped fixes under "JavaScript weight" instead.
- **Rebuilding or migrating the theme** (Luma to Hyvä, a new theme, a headless front end). It is a large project with a large price, too much for a first contact, and the prospect's agency can propose it without us. Recommend fixes that fit the current theme.
- **"Put the tags into one GTM"** when the gtag URLs carry `gtm=` (often `&cx=c&gtm=…`): Google Tag Manager already loads them.
- **AMP pages:** Google stopped requiring AMP for Top Stories in 2021.
- **Meta keywords:** Google has ignored them since 2009.
- **HTTP/2 server push:** Chrome dropped it in 2022.
- **First Input Delay (FID):** INP replaced it as a Core Web Vital in March 2024.
- **"Add a CDN"** for a site that already sits behind one. Look for `x-cache`, `cf-cache-status`, `server: cloudflare` or Fastly headers.
- **Minification or another tiny Lighthouse item** as a finding of its own.
- **Warming the page cache for filter combinations.** On most shops the combinations are too many, so the advice cannot be followed.

When you are not sure a technique is still current, leave it out.
