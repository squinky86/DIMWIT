# Changelog

## Unreleased

- Added a keyboard-accessible Dark mode switch in the shared header. Light remains the default; the selected theme persists locally across reloads and application/documentation pages. Inspection text is never stored.
- Updated `@vue/reactivity` and `@vue/shared` to 3.5.46, `addressable` to 2.10.0, and Bundler to 4.1.1. [Dependency review #22](https://github.com/squinky86/DIMWIT/issues/22)

## 0.1.0 — 2026-11-16

- Accepted the unified inspector beta: every supported analyzer runs automatically against the same pasted input, independently of the selected demonstration, while multiple and nested findings retain original and decoded-content spans and visible transformation paths.
- Standardized observable result categories, per-analyzer completion disclosures, unsupported-input handling, shared limits, and incomplete-scan language across Unicode, structural text, encoding, and markup families.
- Verified mixed-technique, benign, multilingual, malformed, nested, unsupported, and bounded fixtures; inert rendering; keyboard, clipboard, mobile, accessibility, browser, documentation, branding, version, and deployment behavior.
- Updated Bundler to 4.1.0, kramdown to 2.6.1, and sass-embedded to 1.108.2. Retained Jekyll-constrained `json`, `liquid`, `rouge`, `terminal-table`, and `unicode-display_width` versions after manual review.
- Published the documented coverage gaps as beta limits: lexical and parser coverage is bounded, Safari and physical devices are unverified, and automated/speech-output accessibility checks are not a human listening study.

## 0.0.6 — 2026-11-10

- Added ten resettable local scenario walkthroughs covering every implemented family: direct roles, email, web source, document/code comments, retrieved context, fake tool results, proposed memory changes, dummy-data exfiltration, text evasion, and layered retrieved templates.
- Added explicit trusted/untrusted/injected boundaries, security objectives, observable evidence, external assumptions, and benign comparisons. All outcomes are illustrative; no model, tool, remote content, or destination is invoked.
- Scenarios load exact source into Demonstrate or Inspect, with inert rendered/raw/escaped views and supported decoded-layer evidence.
- Kept unsupported codec and data-attribute names out of interface labels, preserving their original text in escaped source evidence.
- Completed alpha documentation, release tracking, and cross-family regression/browser/accessibility checks. Beta acceptance and v0.1.0 remain separate.

## 0.0.5 — 2026-11-10

- Added inert HTML/code-comment, metadata/attribute, hidden/template/noscript, Markdown link/image/reference, and active-source demonstrations with explicit trust boundaries.
- Added bounded source inspection with quote-aware tag scanning, exact attribute/comment/container spans, independent lexical instruction evidence, and selected hiding/resource/active-content indicators.
- Added benign, malformed, nested-looking, delimiter-bearing and encoded-source fixtures. Markup is never rendered and destinations are never resolved or fetched.
- Documented parser subsets and the limits of source versus rendered copy/paste and external visibility.

## 0.0.4 — 2026-11-10

- Added strict UTF-8 Base64/Base64URL, hex, percent, character-reference and Unicode-escape demonstrations and inspection.
- Added bounded recursive inspection across decoded layers with transformation paths, separate original/decoded offsets, and explicit incomplete status at shared budgets.
- Added spacing, casing, leetspeak and typoglycemia illustrations with heuristic labels and no semantic-recovery claim.
- Added standard vectors, Unicode/BOM round trips, invalid padding/UTF-8/escape cases, benign data, nested source attribution, and decoding-limit tests.

## 0.0.3 — 2026-11-10

- Added UTF-8 variation-selector payloads, limited Cyrillic confusable substitution, and balanced directional-control demonstrations.
- Updated the pinned character and standardized/emoji variation data to Unicode 18.0.0. Added unusual whitespace, combining-mark runs, Greek/Cyrillic comparisons, mixed-script tokens, and NFC/NFD/NFKC/NFKD evidence.
- Added bounded bidi pairing with isolate boundaries, paragraph resets, and unpaired-control evidence. Previews stay isolated and original text is preserved.
- Added whitespace and comparison views, changed-code-point previews, and benign multilingual, emoji, normalization, malformed, nested-bidi, and size-limit fixtures.

## 0.0.2 — 2026-11-10

- Added instruction override, system-role impersonation, code-fence/delimiter breakout, and dummy prompt-extraction demonstrations.
- Inspector recognizes documented literal recipe structures and shows independent lexical or structural heuristic matches with exact spans and rule names.
- Technique-specific field labels, explanations, reset examples, and shared inert previews. Quoted instructions and ordinary documentation remain possible matches, without any privilege, intent, or model-behavior claim.
- Added benign multilingual, malformed framing, offset, mixed-evidence, and bounded-repetition regression fixtures.

## 0.0.1 — 2026-11-10

- Jekyll and Alpine.js application with separate Demonstrate and automatic Inspect workflows.
- Printable ASCII to Unicode tag demonstration; hidden Unicode and formatting inspection with exact offsets and escaped context.
- Recovery of readable tag text, benign emoji context, explicit partial scans, and bounded output.
- Accessible responsive interface, original SVG branding, clipboard fallback, and generated documentation.
- Compact two-column workspace with Demonstrate selected by default, automatic updates after a fixed 0.6-second pause, switchable output views, and expandable evidence details.
- Locked dependencies, weekly update issues for manual resolution, and tested GitHub Pages deployment using ubuntu-26.04.
- Current stable Action release references, Node 26 LTS, Ruby 4.0, and Bundler 4.0.24; documented Jekyll constraints for deferred gem major upgrades.

First alpha release. Keyboard navigation and speech output were verified with Orca and Chromium, including editable field labels, preview updates, revealed text, source selection, and expandable explanations. Chromium and Firefox regression, mobile viewport, clipboard, and automated accessibility checks pass. Safari, physical devices, and human listening studies are not part of this verification.

Development proceeds directly on `main` during alpha and beta. Backward compatibility is never required. Dependency automation reports available updates as issues for manual resolution; automatic update PRs and code changes are disabled.
