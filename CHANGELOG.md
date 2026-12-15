# Changelog

All notable changes to numflo.com. Versions follow [semantic versioning](https://semver.org).

## [0.9.2] - 2026-12-15

### Changed

- Titles, headings and descriptions that answer the questions people search for, where the site
  already ranks on the first page: "How much house can I afford?" (affordability calculator), "How
  much do I need to retire?" (retirement calculator), Post Office and bank PPF, and the gratuity
  calculation formula.
- New FAQ: "Is the Post Office PPF calculator different from a bank's?"
- Pages for common amounts link to their calculator by its short name.

### Security

- `cross-spawn` 7.1.2 for three new advisories (Windows command and argument injection), and `minimatch`
  11.0.13. Both are used only by build and test tools. Moderate advisories in `css-what` (via Astro's
  SVG optimiser) have no fix for Astro 7 yet and do not fail the audit.

## [0.9.1] - 2026-11-20

### Security

- Astro 7.4.13 (from 7.3.5) for two moderate advisories (GHSA-mh32-jxcr-mh9f, GHSA-r3h5-4585-7x3w)
  and Vitest 5.1 for its mocker advisories. `npm audit` reports no vulnerabilities at any level.

## [0.9.0] - 2026-11-19

### Added

- Pages for retirement and home-buying questions in English (BRD F-47), 17 in all: "How much do I
  need to retire at 50, 55, 60 and 65?", "How much should I save for retirement per month?",
  "Retirement savings by age" and "How much house can I afford on $40k to $200k a year?". Each
  opens its calculator with the figures filled in, and the calculators link to them.
- "How much mortgage can I afford on my salary?" in the affordability FAQ (English, Spanish, German).

### Changed

- The affordability calculator's English title leads with "Mortgage affordability calculator", the
  search it already ranks for.

### Security

- Dependency updates for new high-severity advisories in `undici`, `vite` (via `launch-editor`) and
  `zod`; all are build and test tools, not code that runs for visitors.

## [0.8.0] - 2026-10-17

### Added

- Pages for common amounts in India (BRD F-46), 39 in all: income tax on 20 salaries from ₹5 lakh
  to ₹50 lakh (both regimes and the break-even deductions), home-loan EMI for 10 amounts from
  ₹10 lakh to ₹1 crore, and SIP returns for 9 monthly amounts. Each opens its calculator with the
  figures filled in.
- "How much do I need to retire?" in the retirement FAQ (English, Spanish, German).

### Changed

- Titles that match what people search for: the retirement calculator ("How much do I need to
  retire?") and the German recurring deposit calculator ("Ratensparvertrag berechnen").

## [0.7.0] - 2026-10-17

### Added

- India pack, in English and always in rupees (BRD F-43 to F-45):
  - Income tax calculator for FY 2026-27 that compares the old and the new regime: slabs, standard
    deduction, rebate, surcharge with marginal relief and cess, and which regime is cheaper.
  - HRA calculator: the tax-exempt part of the house rent allowance, with the 50% limit for the eight
    cities that qualify from 1 April 2026.
  - Gratuity calculator: the 15/26 formula, the ₹20 lakh limit, the one-year rule for fixed-term staff
    under the new labour codes, and the tax-free part.

### Security

- Dependency updates for three advisories: `sharp` (GHSA-wq5f-xc86-pv6w), `source-map-js`
  (GHSA-68fv-2mgg-jv7q) and `http-cache-semantics` (GHSA-ch52-4w7c-c8xp, now patched). The audit
  exception for `http-cache-semantics` is removed, so the audit again has no exceptions.

## [0.6.0] - 2026-10-04

### Added

- German salary pages (BRD F-42): 20 pages such as "3.000 € brutto in netto" with the 2026 net pay for
  every tax class, the breakdown, and a button into the calculator with that salary filled in.
- "Which credit card should I pay off first?" in the credit card payoff FAQ (English, Spanish, German).

### Changed

- Country-specific calculators appear only in the languages of their market (BRD L-20): PPF in English;
  the German salary calculator in German and English. `/de/ppf-rechner`, `/es/calculadora-ppf` and
  `/es/calculadora-de-sueldo-neto-alemania` redirect permanently to that language's home page. Each
  language's home page, menu, footer, sitemap and `llms.txt` list only its own calculators.
- Page titles match the searches people already find us with: "Sparplanrechner mit Dynamik",
  "Preissteigerung berechnen", credit card interest and payment (Spanish), RD calculator.
- The language suggestion is shown only when the page itself exists in the suggested language.

### Security

- Dependency audit: a new advisory for `http-cache-semantics` (GHSA-ch52-4w7c-c8xp) has no patched version
  yet. Astro uses the package only for remote images at build time, which this site does not have, so
  it is a documented exception in `scripts/audit.mjs` that expires on 2026-11-15. Any other high or
  critical advisory still fails the build.

## [0.5.1] - 2026-10-02

### Fixed

- Layout shift when the web font arrives late (up to 0.20 on some pages; Lighthouse fails above 0.1): a
  late font is no longer swapped in mid-page (`font-display: optional` with preload), and the fallback
  is a local font scaled to Inter's metrics so both look alike. A new browser test checks every page
  with a delayed font.
- Production security scan: removed the `Access-Control-Allow-Origin: *` header that Cloudflare Pages adds
  by default (ZAP 10098). The Cloudflare Web Analytics script, which cannot carry an integrity hash
  (ZAP 90003), and Cloudflare's own `/cdn-cgi/` system pages are documented, narrowly scoped exceptions
  in the scan check.

## [0.5.0] - 2026-09-29

### Added

- PPF calculator (India, BRD F-40): maturity value and interest for 15 years or with 5-year extensions,
  one deposit by 5 April or monthly deposits by the 5th, always in rupees.
- German salary calculator 2026 (Brutto-Netto-Rechner, BRD F-41): wage tax, solidarity surcharge and church
  tax per the BMF Programmablaufplan 2026, checked to the cent against an independent implementation in
  20,000 cases; employee social insurance with the 2026 rates and ceilings, minijob and midijob rules.
- Calculators can be tied to one currency, and can leave out the year-by-year schedule.

### Changed

- The English investment calculator is titled "SIP & investment calculator", the name most people search for.

## [0.4.1] - 2026-09-26

### Changed

- Maintenance upgrades: eslint-plugin-astro 3.2 (replaces Dependabot PR #5; needs Node ≥ 22.22.3, now the
  minimum in `engines`), Playwright 1.63, TypeScript 6.0, Astro 7.3.5, and all other dependencies to their
  latest compatible versions. No vulnerabilities (`npm audit`).
- TypeScript 7 is not adopted yet: `@astrojs/check` and `typescript-eslint` do not support it.

## [0.4.0] - 2026-09-26

### Added

- German: every page at `/de/` with German URLs, German number formats, a German glossary and style
  guide, and translations reviewed with the SDLC §4.4 process (back-translation QA).
- `/llms.txt`: an index of every calculator in every language for AI assistants (BRD S-70).
- IndexNow: every release tells Bing and other IndexNow engines about all pages (BRD S-71).
- Swiss francs (CHF), chosen automatically for visitors in Switzerland and Liechtenstein.
- The language suggestion now offers whichever site language matches the browser (English, Spanish or
  German); the 404 page greets visitors in all three.

### Changed

- robots.txt explicitly welcomes search and AI crawlers (ChatGPT, Claude, Perplexity, Google, Apple,
  Bing, DuckDuckGo). The post-build check fails if anything is ever blocked.
- Long words (German compounds) break or hyphenate instead of overflowing on small phones.

## [0.3.0] - 2026-09-25

### Added

- Ten more calculators in English and Spanish (BRD F-30 to F-39): mortgage (with property tax and
  insurance), home affordability, credit card payoff, fixed deposit, recurring deposit, simple interest,
  CAGR, retirement, savings goal and inflation. Each has an explainer, worked example, FAQs and methodology.
- Calculators are grouped into Borrowing, Saving and investing, and Planning on the home page, in the
  header menu and in the footer. Each calculator links to four hand-picked related calculators.

### Changed

- The calculator engine can show percentages and durations (e.g. "2 years 10 months") as well as money,
  list extra figures under the breakdown, and show a specific message when inputs break a rule across
  fields. Rule messages now also appear when the values come from a shared link.
- End-to-end tests cover every page in the route table; a unit test fails if the list drifts.

## [0.2.0] - 2026-09-24

### Added

- Investment (monthly SIP) calculator with an optional yearly step-up (#8).
- Compound interest calculator with a choice of compounding frequency and optional monthly deposits (#8).
- About, Terms of use and Disclaimer pages in English and Spanish, linked from a new footer.
- "Related calculators" links on every calculator page, and a Calculators menu in the header.

### Changed

- All calculators now share one config-driven engine (`src/lib/calculators.ts` and
  `src/scripts/calculator.ts`). Adding a calculator means writing a definition and its translations.
  The loan calculator's behaviour is unchanged.
- Dependabot ignores major versions of TypeScript, Astro and eslint-plugin-astro, and does not update
  Playwright, which is pinned and upgraded by hand.

### Security

- Email spoofing protection for numflo.com: SPF `-all` and DMARC `p=reject` DNS records (numflo.com sends
  no email).

## [0.1.0] - 2026-09-22

### Added

- Project foundation: Astro static site, design system, light and dark themes, responsive layout from 320 px.
- English (default, at `/`) and Spanish (at `/es/`) with localised URLs, a crawlable language switcher,
  hreflang tags and a suggestion banner instead of automatic redirects.
- Loan (EMI) calculator: live results, sliders, currency selector independent of language (USD, EUR, GBP,
  MXN, INR), local number formats, year-by-year schedule and chart, shareable links, explainer and FAQs.
- Default currency chosen from the visitor's country (GB → GBP, US → USD, IN → INR, eurozone → EUR,
  MX → MXN, anything else → USD) via Cloudflare's same-site trace, with time-zone and browser-region
  fallbacks; a shared link or the visitor's own choice always wins (#3).
- Home, privacy and 404 pages in both languages.
- SEO: canonical URLs, sitemap with language alternates, robots.txt, Organization / WebSite /
  WebApplication / BreadcrumbList / FAQPage structured data, Open Graph images.
- Security: strict Content-Security-Policy and security headers, safe parsing of URL parameters.
- Quality gates: 105 unit tests, 163 browser tests (functional, accessibility, responsive, security),
  post-build SEO/CSP checker, Lighthouse CI, CodeQL, npm audit, dependency review, Gitleaks, OWASP ZAP,
  Dependabot.
