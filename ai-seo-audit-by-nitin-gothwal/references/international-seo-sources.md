# International SEO -- Evidence & Sources

Backs every claim in the main skill's International SEO & Localization section, organized by topic with source URLs and key quotes.

## Hreflang

**Placement methods:** Google supports three equivalent methods: HTML `<link>` in `<head>`, HTTP `Link` headers, and XML sitemap `<xhtml:link>` elements — no method is prioritized. Google combines signals from HTML and sitemaps; if the same language-region pair points to different URLs across methods, Google drops that pair. ([Google Search Central](https://developers.google.com/search/docs/specialty/international/localized-versions), [SEJ](https://www.searchenginejournal.com/google-combines-hreflang-signals-from-html-sitemaps/389219/))

**Reciprocal requirement:** "If page X links to page Y, page Y must link back to page X. If not, those annotations may be ignored." Every page must self-reference. Missing self-referencing is the #1 error found by Semrush audits; a study of 374,756 domains found 67% of hreflang implementations had issues. ([Google](https://developers.google.com/search/docs/specialty/international/localized-versions), [Semrush](https://www.semrush.com/blog/hreflang-errors/), [SE Land](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161))

**x-default:** Introduced April 2013; designates the fallback page for unmatched users. Must be included in the complete annotation set on every variant page. ([Google 2013](https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages), [Google 2023](https://developers.google.com/search/blog/2023/05/x-default))

**Codes:** Language = ISO 639-1, Region = ISO 3166-1 Alpha 2. Format `language[-script][-region]`. Common mistake: `en-UK` (should be `en-GB`). ~8.9% of sites using hreflang contain invalid codes. ([Google](https://developers.google.com/search/docs/specialty/international/localized-versions), [SE Land](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161))

**At scale (20+ locales):** `<xhtml:link>` children don't count toward the 50K sitemap URL limit. Sitemap-based hreflang has zero runtime cost. John Mueller: focus hreflang on pages receiving wrong-language traffic, not every page. ([SERoundtable](https://www.seroundtable.com/google-child-elements-dont-count-towards-sitemap-url-limit-34377.html), [SERoundtable](https://www.seroundtable.com/using-hreflang-34127.html), [Yoast](https://yoast.com/hreflang-ultimate-guide/))

**Google vs Bing:** Bing treats hreflang as a "weak signal," relying more on `content-language` meta, `html lang`, ccTLDs, and server location. Implement both for cross-engine coverage. ([Digital Ready Marketing](https://digitalreadymarketing.com/bing-doesnt-use-hreflang-annotation-what-does-it-use/), [Yoast](https://yoast.com/hreflang-ultimate-guide/))

## Canonicalization & i18n

Each locale page must self-canonical. John Mueller: "Don't use a rel=canonical across languages/countries, only use it on a per-country/language basis." ([johnmu.com](https://johnmu.com/hreflang-canonical/), [Google](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls))

Canonical overrides hreflang when they conflict: "If your canonical is pointing somewhere else, Google will follow that and ignore your hreflang annotation." The canonical URL must be one of the hreflang set's URLs, or all hreflang is ignored. ([johnmu.com](https://johnmu.com/hreflang-canonical/), [SEJ](https://www.searchenginejournal.com/google-reminds-that-hreflang-tags-are-hints-not-directives/546428/))

Near-duplicate regional variants: Mueller (2023) — "If the content is completely the same...we may just show one version -- even if hreflang is present." Duplicate detection runs before hreflang evaluation; substantive content differences beyond currency symbols are needed to keep both indexed. ([International Web Mastery](https://internationalwebmastery.com/blog/how-google-handles-canonicalization-of-same-language-duplicate-near-duplicate-pages/), [Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites))

Pagination: each paginated page in each locale gets its own self-referencing canonical; `rel="next/prev"` was deprecated March 2019. ([Google](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading))

## International Sitemaps

Each `<url>` entry needs `<xhtml:link>` alternates for every locale, requiring the `xmlns:xhtml` namespace. Split sitemaps by content type, not locale (locale-split creates reciprocal-maintenance problems). ([Google](https://developers.google.com/search/docs/specialty/international/localized-versions), [Lumar](https://www.lumar.io/office-hours/hreflang/))

Size limits: 50,000 URLs / 50MB per sitemap; only `<loc>` counts toward the 50K limit, but file size becomes the bottleneck with full hreflang — plan 2,000–5,000 URLs per sitemap. ([Google](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [SERoundtable](https://www.seroundtable.com/google-sitemap-50-000-limit-based-on-location-urls-not-alternative-urls-33843.html))

Next.js caveat: `alternates.languages` does not auto-include a self-referencing `<xhtml:link>` — add the current locale explicitly. ([Next.js docs](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap))

## URL Structure

Google treats subdirectories and subdomains as equivalent; URL parameters (`?lang=en`) are "not recommended." ([Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites))

Set `/` as x-default and put each language in its own prefix — otherwise "to Google it can look like '/' is a separate page from the others." ([Google 2023](https://developers.google.com/search/blog/2023/05/x-default), [Google 2014](https://developers.google.com/search/blog/2014/05/creating-right-homepage-for-your))

Avoid IP/Accept-Language content negotiation — Googlebot crawls from US IPs without Accept-Language headers, so separate URLs + hreflang are required. ([Google](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages))

Trailing slash consistency matters: Mueller (2025) — "Consistency is the biggest technical SEO factor." ([SERoundtable](https://www.seroundtable.com/google-consistency-seo-40427.html))

Search Console's International Targeting report is deprecated; geotargeting now relies on hreflang, content-language signals, and linking patterns. ([Google Support](https://support.google.com/webmasters/answer/12474899?hl=en))

Framework locale modes: use `localePrefix: 'always'` (next-intl) or equivalent — never hide locale from URLs. ([next-intl docs](https://next-intl.dev/docs/routing/configuration), [Next.js discussion](https://github.com/vercel/next.js/discussions/18419))

## Content Quality Across Locales

Google removed longstanding guidance against auto-translated content in mid-2025: "Our policies do not strictly define content that has been translated by AI as spam." Intent and quality matter more than method. ([Google Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies), [Glenn Gabe](https://www.gsqi.com/marketing-blog/auto-translating-content-google-scaled-content-abuse/), [SE Land](https://searchengineland.com/google-comments-on-reddits-use-of-ai-to-translate-its-pages-456908))

Thin locale pages: "Localized versions of a page are only considered duplicates if the main content of the page remains untranslated." Don't noindex or cross-locale-canonical unwanted locale pages — better to not create them at all if they can't be genuinely helpful. ([Google](https://developers.google.com/search/docs/specialty/international/localized-versions), [Google](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget))

Helpful Content System (merged into core ranking March 2024) is a site-wide signal — low-quality translated pages can drag down the whole site's performance. ([Google Blog](https://developers.google.com/search/blog/2022/08/helpful-content-update), [Amsive](https://www.amsive.com/insights/seo/googles-helpful-content-update-ranking-system-what-happened-and-what-changed-in-2024/))

Partial translation is a bad pattern: "Translating only the boilerplate text of your pages while keeping the bulk of your content in a single language...can create a bad user experience." Google uses visible content, not the `lang` attribute, to determine page language. ([Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites))

Crawl budget is only a real concern at 1M+ pages or 10K+ pages changing daily, but broken hreflang links waste budget and invalidate signals regardless of site size. ([Google](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget), [Google Blog](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot))

Locale-specific trust signals Google looks for: local addresses/phone numbers, local language and currency, links from local sites, and Business Profile signals. ([Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites))

