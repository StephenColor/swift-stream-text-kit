![StreamTextKit](assets/banner.svg)

# StreamTextKit

**Token-by-token AI text, laid out at 120 Hz.**

Every chat app showing a model's answer re-parses the whole transcript on every token.
It works for a paragraph and falls apart at a screenful: the text storage is rewritten,
TextKit re-lays out everything, the scroll jumps, the caret flickers. StreamTextKit is
the engine that does it incrementally — **one block re-parsed, one attributed string
rebuilt, one block re-measured, one sparse write into the text storage.**

Pure Swift · UIKit · iOS 15+ · no dependencies · no SwiftUI · TextKit 2 on iOS 16+ ·
TextKit 1 on iOS 15 · Swift 6 strict-concurrency clean

**[English](README.md) · [中文](README_ZH.md)**

---

## The cost of a token

| A naive chat screen, per token | StreamTextKit, per token |
|---|---|
| re-parse the whole answer | re-parse **the block being written** |
| rebuild the document's attributed string | rebuild **one block** |
| re-measure every height | re-measure **one block**, the rest hit a cache |
| replace the whole `NSTextStorage` | replace **the changed suffix** |
| yank the scroll to the bottom | follow the tail while the reader is at the bottom |

![The cost of a token](assets/01-streaming.png)

The parser keeps every finished block immutable. That one invariant is what the
renderer, the height cache and the text view rely on — and what the test suite
proves: a document fed in one-character deltas produces exactly the same blocks,
spans and text as the same document parsed in one go.

```swift
import StreamTextKit

final class ChatViewController: UIViewController {
    private let text = StreamTextView(theme: .dark)

    override func viewDidLoad() {
        super.viewDidLoad()
        text.frame = view.bounds
        text.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(text)
        text.isStreaming = true          // caret at the end, tail following on
    }

    func receive(_ token: String) {
        text.append(token)               // markdown, emoji and code fences welcome
    }

    func complete() {
        text.finishStreaming()
    }
}
```

## What is inside

**`MarkdownStreamParser`** — headings, fenced code with an info string, quotes, bullet,
ordered and task lists with nesting, rules, soft and hard breaks, and inline bold,
italic, bold-italic, code, strikethrough, links and escapes. An unmatched marker stays
visible and becomes a range the moment its pair arrives, so a half-written `**` never
eats the text after it. Finished blocks keep their `MarkdownBlockID` for ever.

![The pipeline](assets/02-incremental.png)

**`MarkdownAttributedRenderer`** — one block to one attributed string, with the theme's
fonts (Dynamic Type aware), a language label and syntax colours for code, a bar for
quotes and hanging indents for lists.

**`CodeHighlighter`** — a lexer, not a regex. Swift, JavaScript/TypeScript, Python,
JSON, shell and SQL: keywords, types, strings with escapes, triple quotes and template
literals, numbers with radix prefixes, line and block comments, attributes and calls.

![The highlighter](assets/04-code.png)

**`StreamTextLayoutEngine`** — heights with a per-block cache. TextKit 2 on iOS 16+,
TextKit 1 on iOS 15, both headless. A closed block is served by its cached height; only
the block being written is measured again.

**`StreamTextView`** — a `UITextView` underneath (selection, links, accessibility,
Dynamic Type, the system text engine) with an incremental write on top, selection
preserved across updates, a tail-follow that stops when the reader drags and resumes at
the bottom, and an optional caret that is a view rather than a character — so
`documentText` is exactly what a copy button should copy.

**`StreamTextEngine`** (actor) + **`StreamTextPacer`** — parsing off the main actor,
published as `AsyncStream<MarkdownDocumentUpdate>`, written at most once per main-loop
turn.

## Measured, not estimated

| Benchmark | What it does | Mean (XCTClockMetric) | Peak memory |
|---|---|---|---|
| Streaming parse | a 12 KB answer fed in 16-character deltas | **12.0 ms** (RSD 8.3%) | 32.0 MB |
| Incremental layout | one changed block out of 120, width 345 | **92 µs** (RSD 18.3%) | 32.2 MB |
| Attributed render | 120 blocks, full rebuild | **2.0 ms** (RSD 3.1%) | 45.7 MB |
| Code highlight | a 160-line Swift file | **3.0 ms** (RSD 2.6%) | 31.9 MB |
| Live view apply | 110 token writes into a real `UITextView` | **50.0 ms** total, ≈0.45 ms each | 35.9 MB |

Every number is extracted from the CI log by `tool/extract_metrics.py`; the panel in
`assets/03-benchmarks.png` is rendered from that file, so a screenshot cannot drift from
what the CPU did.

![Benchmarks](assets/03-benchmarks.png)

## Verified on real Apple tooling

Latest verified run: [`48284820600`](https://github.com/StephenColor/swift-kits-ci/actions/runs/48284820600) — `success` (all three packages green)

| Package | Tests | Warnings | Benchmarks (XCTClockMetric) |
|---|---|---|---|
| `swift-stream-text-kit` | **196 executed, 0 failures** (4.7 s) | **0** | parse 12.0 ms · layout 92 µs · render 2.0 ms · highlight 3.0 ms · view apply 50.0 ms / 110 writes |

Toolchain: Xcode 26.6, Apple Swift 6.3.3, `macos-latest` + iOS Simulator; flags
`-strict-concurrency=complete -warnings-as-errors`. The same run builds, installs, launches
and screenshots the demo app.

The same job builds, installs, launches and screenshots the bundled demo app
(`Examples/StreamTextDemo`), so a change that compiles but does not run cannot ship.

![The demo app](assets/06-demo.png)

## Supported markdown

A documented subset of GFM — the part model output actually uses. Headings, fences,
quotes, lists, task lists, rules, bold/italic/bold-italic, inline code, strikethrough,
links, images and escapes. Not supported on purpose: setext headings (they would rewrite
a finished block), reference links, raw HTML and tables. Anything unrecognised stays
visible text.

## Requirements

* iOS 15.0+, Swift 5.9+, Xcode 15+
* No third-party dependencies (`Foundation`, `UIKit`, `QuartzCore`)
* No SwiftUI

## Verified Tests & Fixed-Bug Log

- **Test suite — 196 XCTest cases: 196 passed, 0 skipped, 0 failing.** GitHub Actions run `48284820600` (commit `bcc2e4b`), Xcode 26.6 / Swift 6.3.3, iOS Simulator, `-strict-concurrency=complete -warnings-as-errors` — 0 Swift warnings.
- **Real bugs found after the suite was green: 11** — parsing · TextKit · streaming.
- **From the bug log (quoted from the audit record):**

> A closing fence at stream end rendered as code; 1...2 produced a phantom .2; CRLF documents became one long line because "\r\n" is a single Swift Character; nested bold and italic overwrote each other.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 2,133 tests and 45 real bugs across the ten Swift/UIKit kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** It contains README, licence, diagrams and screenshots; the full Swift package source, the 196-test XCTest suite and `Examples/StreamTextDemo` ship in the paid ZIP. No `.swift` files live here.
- **Stack:** pure Swift / UIKit, iOS 15+, Swift 5.9+; TextKit 2 on iOS 16+, TextKit 1 on iOS 15; Foundation + UIKit + QuartzCore only — no SwiftUI, no third-party dependencies.
- **Markdown is a documented subset of GFM, not full Markdown.** Not supported on purpose: setext headings, reference links, raw HTML and tables; anything unrecognised stays visible text.
- **Syntax colouring ships for six languages:** Swift, JavaScript/TypeScript, Python, JSON, shell and SQL.
- **It renders text; it does not talk to a model or manage a conversation.** Parsing runs off the main actor and the view writes at most once per main-loop turn; streaming transport, tool calls and persistence are yours.
- **The demo is built in CI:** the same job builds, installs, launches and screenshots `Examples/StreamTextDemo`; benchmarks are `XCTClockMetric` numbers from the GitHub Actions macOS runner + iOS Simulator.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full Swift package source, the 196-test XCTest suite, `Examples/StreamTextDemo` with its own Xcode project, the English + Chinese README and the commercial licence (no CHANGELOG ships in this ZIP). This repository shows the README, diagrams and screenshots — there is no source code here.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the software in unlimited applications you own, operate, or build as work-for-hire for a client; modification and closed-source distribution allowed. Reselling or redistributing the source is not allowed. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Swift/UIKit kits for **$19.90** in the [Swift/UIKit 10-in-1 Bundle](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit-bundle) (vs $29.00 individually · save $9.10 / 31% · 2,133 tests: 2,130 passed, 3 skipped, 0 failures, 0 warnings · 30-day refund).

## Getting it

The full source, the test suite and the demo app are on Gumroad — one-time purchase,
commercial licence:

**[StreamTextKit for iOS — incremental streaming text engine](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit)** — **$2.90**, or **$15** on [Codester](https://www.codester.com/items/79097/).

This repository is the public showcase: documentation, screenshots and the API tour. It
contains no source code.

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every number measured by `XCTMetric` on `macos-latest`, `$2.90` each on Gumroad, the first three also on Codester at `$15`:

| Kit | What it is | Buy |
| --- | --- | --- |
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** *(this kit)* | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).
