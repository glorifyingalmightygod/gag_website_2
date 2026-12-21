# NT Book Survey — Build Plan & Progress

_Started: 2026-12-19_

Output JS files: `content/nt/[bookname].js` (each loaded in `index.html` **after** `content/new-testament.js`, so it overrides the short placeholder; remove the placeholder line from `new-testament.js` when a book is done)
Source text: none provided so far — pages are written from standard scholarship. If the user supplies a text file for a book, build from it instead.

**Template:** `content/nt/matthew.js` (Gospels / Acts), `content/nt/philemon.js` (short letters). Same CSS classes and template rules as the OT books — see `ot_book_progress.md` → "Template Rules".

---

## 📋 Build Plan (in order)

| Phase | Books | Size | Sessions | Notes |
|-------|-------|------|----------|-------|
| ✅ **1. Tiny letters** | Philemon, 2 John, 3 John, Jude | 1 chapter each | 1 | Short pages; passage-by-passage summary instead of chapter grid |
| ✅ **2. Gospels** | ~~Matthew~~, Mark, Luke, John | 16–28 ch | 3 | Chapter grids split in 2–3 groups (Matthew pattern). Luke/John are large like Matthew |
| ✅ **3. Acts** | Acts | 28 ch | 1 | Group by Jerusalem → Judea/Samaria → ends of the earth (1:8) |
| ✅ **4. Paul's major letters** | Romans, 1 Corinthians, 2 Corinthians, Galatians | 6–16 ch | 2 | 2 books per session |
| ✅ **5. Prison letters** | Ephesians, Philippians, Colossians | 4–6 ch | 1 | Philemon already done in Phase 1 |
| ✅ **6. Thessalonians + Pastorals** | 1–2 Thessalonians, 1–2 Timothy, Titus | 3–6 ch | 1–2 | Short letters, batch together |
| ✅ **7. General letters** | Hebrews, James, 1 Peter, 2 Peter, 1 John | 3–13 ch | 2 | Hebrews is the biggest (many OT connections) |
| ✅ **8. Prophecy** | Revelation | 22 ch | 1 | Chapter groups by the seven churches / seals / trumpets / bowls / new creation |

**Agent workflow (worked well 2026-12-19):** 1 background agent per 2 books, each told to read `content/nt/philemon.js` as template and write only its own files; I wire index.html + new-testament.js myself. Then: static checks script, grep superlatives / leaked brief wording ("it is wise to say…" slipped into 1 Thess once), overflow sweep, 1 screenshot.

**Token-saving rules:** template is already set — don't re-read OT reference files; one screenshot per new *group* (not per book); use the scrollWidth overflow sweep for the rest; batch small books.

---

## NT-specific section adaptations (vs. the OT template)

| OT section | NT replacement | Used in |
|------------|----------------|---------|
| Foreshadows of Jesus Christ | **How [Book] Presents Jesus Christ** (Gospels) / **Christ in [Book]** (letters) | All NT books |
| Prophecies and Their Fulfillment | **OT Prophecies Fulfilled in Jesus** + **Prophecies Spoken by Jesus** (Gospels); **Old Testament Background and Connections** (letters with heavy OT use, e.g. Jude, Hebrews); omitted when the book has none (e.g. Philemon) | Varies |
| Chapter-by-Chapter Summary | **Passage-by-Passage Summary** (`bk-chapters-grid`, items labelled by verse range) | 1-chapter books |
| Two-column intro grid | Use `repeat(auto-fit,minmax(min(280px,100%),1fr))` — the `min()` stops it overflowing on phones | All NT books |

Book-specific extra sections are welcome where they help (e.g. Matthew's "Five Great Discourses").

---

## ✅ Progress — 27 of 27 (complete)

| # | Book | File | Status |
|---|------|------|--------|
| 1 | Matthew | `content/nt/matthew.js` | ✅ Done (2026-12-19) — five discourses section, 3 chapter groups |
| 2 | Mark | `content/nt/mark.js` | ✅ Done (2026-12-21) |
| 3 | Luke | `content/nt/luke.js` | ✅ Done (2026-12-21) |
| 4 | John | `content/nt/john.js` | ✅ Done (2026-12-21) |
| 5 | Acts | `content/nt/acts.js` | ✅ Done (2026-12-21) |
| 6 | Romans | `content/nt/romans.js` | ✅ Done (2026-12-21) |
| 7 | 1 Corinthians | `content/nt/1corinthians.js` | ✅ Done (2026-12-21) |
| 8 | 2 Corinthians | `content/nt/2corinthians.js` | ✅ Done (2026-12-21) |
| 9 | Galatians | `content/nt/galatians.js` | ✅ Done (2026-12-21) |
| 10 | Ephesians | `content/nt/ephesians.js` | ✅ Done (2026-12-19) |
| 11 | Philippians | `content/nt/philippians.js` | ✅ Done (2026-12-19) |
| 12 | Colossians | `content/nt/colossians.js` | ✅ Done (2026-12-19) |
| 13 | 1 Thessalonians | `content/nt/1thessalonians.js` | ✅ Done (2026-12-19) |
| 14 | 2 Thessalonians | `content/nt/2thessalonians.js` | ✅ Done (2026-12-19) |
| 15 | 1 Timothy | `content/nt/1timothy.js` | ✅ Done (2026-12-19) |
| 16 | 2 Timothy | `content/nt/2timothy.js` | ✅ Done (2026-12-19) |
| 17 | Titus | `content/nt/titus.js` | ✅ Done (2026-12-19) |
| 18 | Philemon | `content/nt/philemon.js` | ✅ Done (2026-12-19) |
| 19 | Hebrews | `content/nt/hebrews.js` | ✅ Done (2026-12-19) |
| 20 | James | `content/nt/james.js` | ✅ Done (2026-12-19) |
| 21 | 1 Peter | `content/nt/1peter.js` | ✅ Done (2026-12-19) |
| 22 | 2 Peter | `content/nt/2peter.js` | ✅ Done (2026-12-19) |
| 23 | 1 John | `content/nt/1john.js` | ✅ Done (2026-12-19) |
| 24 | 2 John | `content/nt/2john.js` | ✅ Done (2026-12-19) |
| 25 | 3 John | `content/nt/3john.js` | ✅ Done (2026-12-19) |
| 26 | Jude | `content/nt/jude.js` | ✅ Done (2026-12-19) |
| 27 | Revelation | `content/nt/revelation.js` | ✅ Done (2026-12-21) |
