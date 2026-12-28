# Changelog

All notable changes to `vrakhir` are documented in this file.

## [v0.2.5] - 2026-12-28

- **German readability and AEO support (`--lang de`)**: Added German alongside English and Spanish. Language is auto-detected from `<html lang="de">`, `de-DE`, `de-AT`, `de-CH`, text heuristics, or forced with `--lang de`. Readability uses Flesch-Amstad (`180 - ASL - 58.5 * ASW`), German syllable counting (umlauts, diphthongs, doubled long vowels, `qu`, and `y`), German transition words and phrases, Satzklammer-aware `werden`-passive detection, and German abbreviation/ordinal sentence splitting. AEO recognizes German W-Fragen and verb-first question headings on both standard and fast audit paths. Declared unsupported languages now emit a single warning instead of silently falling back to English scoring.

## [v0.2.4] - 2026-12-27

- **Local business AI-answer checks (`--location`/`--town`, `--service`, `aeo-local-title`, `aeo-local-basics`)**: Added optional `--location` (alias `--town`) and `--service` flags on `check` and `site` so AI agents can pass a business's town(s) and core service(s) for sub-millisecond deterministic checks. Emits plain warnings when `<title>` is missing the town or service (handling EN/ES accents, natural phrasing, multi-town lists, and stripping trailing 2-letter state qualifiers like `TX` in `"Austin, TX"`), plus checks H1/intro presence, `LocalBusiness` JSON-LD, and phone contact (`tel:` link or schema `telephone`). Also infers the town zero-config when `LocalBusiness` JSON-LD already declares `addressLocality` or `areaServed`, and skips utility/legal pages (`/privacy-policy`, `/terms`, `/404`, etc.) during whole-site sweeps.
- **Upgraded `LocalBusiness` JSON-LD validation**: Separated `LocalBusiness` and ~45 common Schema.org subtypes (`Plumber`, `Dentist`, `Restaurant`, `Attorney`, `Electrician`, `HVACBusiness`, `AutoRepair`, etc.) from `Organization`, validating `name`, `address` + nested `address.addressLocality`, `telephone`/`contactPoint`, and `url`.

## [v0.2.3] - 2026-12-26

- **Live `llms.txt` link resolution (`aeo-llms-links-health`)**: `vrakhir site` now checks that pages listed in `/llms.txt` (up to 50 unique URLs, including relative paths) actually resolve with HTTP 200. Reuses already-crawled responses from the site audit and batch-probes remaining links in the existing parallel `curl --parallel` pass, flagging non-200 or unreachable URLs as errors and redirecting URLs as warnings (skipped with `--no-link-check`).

## [v0.2.2] - 2026-12-26

- **License**: Switched project license to the standard MIT License.

## [v0.2.1] - 2026-12-26

Maintenance release updating the project and release builds to Blood `v0.0.24`.

- **Blood `0.0.24` toolchain upgrade**: Pinned `toolchain: "0.0.24"` in `package.blood`, updated the build requirement in `README.md`, and enabled `BLOOD_TOOLCHAIN_AUTO=1` in the release CI workflow.
- **Ownership compatibility**: Cloned borrowed `resp.body` in `run_site_command` to satisfy Blood `0.0.24`'s stricter borrowed-view ownership checks.

## [v0.2.0] - 2026-12-26

A major upgrade driven by technical SEO and AEO feedback, with zero performance regression on local audits (30-page local site audit stays flat at ~1.39 ms).

### Technical SEO & Live Probes
- **Canonical mismatch detection (`seo-canonical-mismatch`)**: Compares normalized `<link rel="canonical">` against the fetched/effective URL on live audits, flagging scheme, host, or path drift with zero extra network calls.
- **Canonical target validation (`seo-canonical-target`)**: Probes canonical URLs in parallel via `curl --parallel` to catch canonicals pointing to 3xx redirects or 4xx/5xx errors.
- **Sitemap health summary (`site-sitemap-health`)**: Dedicated site-level check in `vrakhir site` summarizing sitemap URLs that return non-200, redirect, are marked `noindex`, or canonicalize elsewhere.
- **Live `og:image` reachability (`seo-og-image-status`)**: Verifies Open Graph image URLs return HTTP 200 in the parallel status batch on live checks and sites (skipped with `--no-link-check`).

### AI Search Readiness (AEO)
- **`robots.txt` vs. WAF/CDN reachability (`--probe-ai-bots` / `aeo-crawler-waf-block`)**: Opt-in flag on `check` and `site` that probes key AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `OAI-SearchBot`) in parallel and flags contradictions where `robots.txt` allows a bot that gets blocked (`403`/`429`/`503` or Cloudflare challenge) by a CDN or firewall.

### Structured Data Drift
- **JSON-LD vs. visible page content (`seo-schema-content-mismatch`)**: Cross-checks parsed JSON-LD claims against visible HTML text with lazy normalization and zero overhead on pages without JSON-LD:
  - `FAQPage`: verifies `Question.name` appears in visible headings or body text.
  - `Product`, `Offer`, and `RealEstateListing`: verifies `name` and `offers.price` digits (handling formatted prices like `$1,200`, `1.250,00`, and `49,99 €`) appear on the page.
  - `Article`, `BlogPosting`, and `NewsArticle`: verifies `headline` matches `<h1>`, `<title>`, or visible body.
  - `BreadcrumbList`: verifies item names appear in `<nav>` breadcrumbs or visible page text.

### History, Diffs & CI Gating
- **Persistent and flapping issue detection**: `vrakhir diff` now inspects up to 5 recent runs in a single batched SQLite query to classify failing checks as persistent (with consecutive run counts) or flapping.
- **Crawl-noise awareness**: Flags transient `fetch-error` failures and crawled page-count changes in `vrakhir site` diffs so score deltas are not confused with network noise.
- **`--fail-on-regression` flag**: Exits with code `1` on `check` or `site` whenever a run introduces regressed checks or negative score deltas compared to the previous run.

## [v0.1.3] - 2026-12-26

Major performance release cutting local audit wall time to ~0.58 ms per page (~0.17 ms in-process) and ~4.2 ms for a 30-page local site.

- **AVX2 SIMD scanners**: Added two-stage AVX2 keyphrase candidate collection (18.4 GB/s), fused AVX2 text-to-`<` scanning, and `u8x32` word/punctuation scanners in readability and AEO checks.
- **Zero-copy & summary fast paths**: Added `parse_document_for_audit_summary` with inline audit summary counters, stack `TagAttrs`, single-chunk zero-copy slices, quote-parity tag skipping, and inline closing tags.
- **Parallel site auditing**: Parallelized file I/O and prominent-term extraction, capped site worker concurrency to 8, and deduplicated link resolution.
- **Updated benchmarks**: Refreshed README performance measurements for single-page, 30-page site, and localhost runs.

## [v0.1.2] - 2026-12-26

- **2.3x faster site audits**: Optimized HTML tag, attribute, and path handling fast paths plus direct JSON emission.
- **Documentation**: Added performance benchmarks and binary size details to `README.md`.
- **Release CI fix**: Passed `--repo` explicitly to `gh release` commands in the publish workflow.

## [v0.1.1] - 2026-12-26

- **Compact, fast release builds**: Enabled `--opt s --lto full` and binary stripping for smaller, faster native binaries.
- **Parser & checker optimizations**: Eliminated per-tag and text-chunk allocations in the HTML parser and entity decoder, added single-pass sentence scanning and zero-alloc EN/ES syllable counters, precomputed prepared terms and O(1) site link graphs, and switched to zero-copy JSON encoding.
- **Testing**: Added 6 `std.Tape` fuzz harnesses and effect-sandboxed tests (`MemFs`, `Env.Test`, `Stdio.Capture`, `@budget`).

## [v0.1.0] - 2026-12-26

Initial public release of **vrakhir**, a fast native CLI written in Blood for SEO, readability (EN/ES), structured data, and AEO audits with built-in SQLite history.
