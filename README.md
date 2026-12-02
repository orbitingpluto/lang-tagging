# Non-Latin Automatic Language Tagger

An open-source tool that finds non-Latin text in HTML and wraps it in `<span lang="xx">` tags, so screen readers switch to the right pronunciation.

It was built for accessibility work on digital textbooks (for example, language-learning books in Pressbooks), where manually tagging every non-English passage is slow, repetitive, and easy to get wrong.

**Try it:** [Non-Latin Language Tagger](https://orbitingpluto.github.io/lang-tagging/)

## Why this matters

When a screen reader meets text in another language without a language tag, it reads it with the wrong pronunciation engine, or skips it. Marking up language changes is required by:

- WCAG 2.2 Success Criterion 3.1.2, *Language of Parts*
- EPUB Accessibility 1.1
- DAISY

## How it works

1. **Paste** an HTML fragment (the body content you would paste into the Pressbooks code editor).
2. **Find non-Latin text.** The tool detects each run of non-Latin script and suggests a language.
3. **Review.** Every tag shows up highlighted in a live preview. Click one to confirm it, pick another language, or remove it.
4. **Finish.** The tool checks that nothing is unresolved, strips its review markers, and gives you clean HTML to copy.

```html
<!-- input -->
<p>안녕하세요 means hello.</p>

<!-- after "Find non-Latin text" (review version, with markers) -->
<p><span lang="ko" data-candidates="ko">안녕하세요</span> means hello.</p>

<!-- after "Finish" (publishable) -->
<p><span lang="ko">안녕하세요</span> means hello.</p>
```

## Design principles

**It is not a language detector.** The people using it already know which language they are tagging. The tool's real job is to (1) reliably find non-Latin runs, (2) pre-fill a sensible default, and (3) make a human confirm or override each tag.

- **A human reviews every tag.** Review markers (`data-*` attributes) exist only in the intermediate version, never in final output.
- **Ambiguous cases are not guessed silently.** Han characters alone could be Chinese or Japanese, so they are flagged as low confidence and the reviewer must choose. Low-confidence spans are not tagged until confirmed, and finishing is blocked until they are.
- **Scripts shared by several languages** (Arabic, Cyrillic, Devanagari, and others) default to the most widely spoken candidate, ranked by estimated speaker population, with the other candidates offered for review.
- **Finishing refuses to publish unresolved tags.** If any span still needs a language, you get a list of what to fix instead of broken output.
- **Language codes are ISO 639-1 (two letters) only.** Finishing checks the code against the real list, so `zz` is rejected even though it has two letters. Author-written tags such as `zh-Hant` are preserved untouched.
- **Existing markup is preserved.** Elements, attributes, and author-written `lang` tags stay as they are. Tags the author already wrote are highlighted for review but are not overwritten.

### What gets tagged

| Content | Behavior |
|---|---|
| Non-Latin script text | Wrapped in a `<span lang="xx">` |
| Punctuation inside a run | Stays inside the span |
| Emoji, symbols, currency, em dashes | Never absorbed into a language span |
| Western digits (0-9) next to non-Latin text | **Optional**, controlled by a toggle (useful for textbooks where learners have not learned the numerals yet) |
| Native non-Latin digits (٠-٩, ۰-۹) | Treated as part of the script, unaffected by the toggle |
| Japanese (Han + Hiragana + Katakana mixed) | Unified into one `ja` run |
| Text inside `<script>` and `<style>` | Skipped |

## Run it locally

Requires Node.js.

```bash
git clone https://github.com/orbitingpluto/lang-tagging
cd lang-tagging
npm install
npm run web        # starts the web UI with Vite
```

Other commands:

```bash
npm test              # run the automated test suite (Vitest)
npx tsc --noEmit      # type-check
npm run build:web     # build the web UI into dist/
```

> Use `npm install` rather than `npm ci` for now. The lockfile and `package.json` currently disagree on the Vite version.

## Use it as a library

The core is plain TypeScript with no UI dependency. Import it directly:

```ts
import { tagHtml } from "./core/span-insert";
import { finalizeHtml } from "./core/finalize";

// Step 1: tag, producing review-mode HTML
const review = tagHtml(html, { includeNumbers: false });

// ...a human reviews and edits the tags...

// Step 2: validate and strip markers
const result = finalizeHtml(reviewedHtml);

if (result.ok) {
  console.log(result.html);          // publishable HTML
} else {
  console.log(result.unresolved);    // [{ index, text }, ...] spans still needing a language
}
```

Both functions expect an HTML **fragment**, not a full document. `<html>`, `<head>`, and `<body>` wrappers are silently dropped by the parser.

## Project structure

```
core/         detection, run building, language resolution, HTML tagging, finalizing
data/         script-to-language tables and a hand-written test corpus
scripts/      data generators and demos (not shipped)
test/         automated tests
web-ui/       the browser interface (no framework)
```

**How the pipeline works:** the HTML is parsed with `parse5`, and each text node is split into graphemes. Each grapheme's Unicode script is looked up, graphemes are grouped into runs (with rules for punctuation, whitespace, digits, and symbols), and each run gets a default language and a ranked candidate list from CLDR-derived data files. Only text nodes are edited, then the HTML is serialized back out.

**Stack:** TypeScript (strict), Vitest, Vite (web UI only), `parse5`, `unicode-properties`.

## Known limitations

- **Runs split at inline tags.** `<p>قال <em>مرحبا</em> لهم</p>` produces separate spans, because each text node is processed on its own. This keeps formatting edits from creating misnested markup.
- **Arabic-script languages default to the most-spoken candidate** (usually `ar`). Urdu, Persian, and others need a human to correct them. Distinguishing them automatically was deliberately left out of v1.
- **Han-only text defaults to Chinese** (low confidence, Japanese offered). Japanese is detected when kana appears in the same cluster.
- **Languages without a two-letter ISO 639-1 code are out of scope.**
- **Re-running the tagger on already-reviewed content** can nest a generated span inside an author's tag in some cases (for example, an author tag for Kurdish in Arabic script). The review UI highlights these, but the tagger does not prevent them. The recommended workflow is: tag once, review, finish.
- **`xml:lang` is not recognized in the review UI.**
- **Some trailing punctuation** (such as a final period) may stay inside the language span.
- **HTML is normalized on the way through.** `parse5` repairs malformed markup and may change how character references are spelled (for example, `&#8364;` becomes `€`). Meaning is preserved, but the source is not byte-identical.
- **No automated tests for the web UI logic yet.** The core has an automated test suite, and the UI was checked manually.