# GAG Website — Full Progress Report
_Last updated: 2026-12-21_

---

## ✅ FULLY COMPLETE

### Old Testament Survey — 39 of 39 Books (Full Survey Pages) 🎉

| Group | Books | Status |
|-------|-------|--------|
| Pentateuch (5) | Genesis, Exodus, Leviticus, Numbers, Deuteronomy | ✅ Full survey |
| Historical (12) | Joshua, Judges, Ruth, 1 Samuel, 2 Samuel, 1 Kings, 2 Kings, 1 Chronicles, 2 Chronicles, Ezra, Nehemiah, Esther | ✅ Full survey |
| Poetry & Wisdom (5) | Job, Psalms, Proverbs, Ecclesiastes, Song of Solomon | ✅ Full survey |
| Major Prophets (5) | Isaiah, Jeremiah, Lamentations, Ezekiel, Daniel | ✅ Full survey |
| Minor Prophets (12) | Hosea, Joel, Amos, Obadiah, Jonah, Micah, Nahum, Habakkuk, Zephaniah, Haggai, Zechariah, Malachi | ✅ Full survey |

**The entire Old Testament survey is complete — Genesis through Malachi.**

Each OT book page includes: book-meta-bar, 2-col intro + timeline, Key Persons table, Places table, Book Structure, Chapter grids, Key Verses, Foreshadows of Christ, Theme Tags, Teaching Plan, Life Lessons, Summary Banner.

---

### Special Pages

| Page | Status | Notes |
|------|--------|-------|
| Home | ✅ Complete | Welcome text, hero, visit counter, daily verse (EN + Telugu) |
| Gospel Presentation | ✅ Complete | 10 Q&A format, bilingual (EN + Telugu), salvation prayer, next steps |
| Audio Podcast | ✅ Complete | 1 episode live — Jeremiah 1:8 "Do Not Be Afraid"; sticky verse banner |
| Video Podcast | ✅ Complete | Firebase-powered, live grid; admin panel at `yoursite.com/#admin` |
| Upload Sermon Form | ✅ Complete | Working form via formsubmit.co → glorifyingalmightygod@gmail.com |
| Contact Us | ✅ Complete | Email, YouTube, Facebook, Instagram, WhatsApp Community + Group (with QR codes) |

---

### Bible Doctrine Survey (10 Doctrines)

All 10 doctrines are written and live — medium-depth bullet point format:

| # | Doctrine | Status |
|---|----------|--------|
| 1 | Doctrine of Scripture (Bibliology) | ✅ Written |
| 2 | Doctrine of God (Theology Proper) | ✅ Written |
| 3 | Doctrine of Christ (Christology) | ✅ Written |
| 4 | Doctrine of the Holy Spirit (Pneumatology) | ✅ Written |
| 5 | Doctrine of Man (Anthropology) | ✅ Written |
| 6 | Doctrine of Sin (Hamartiology) | ✅ Written |
| 7 | Doctrine of Salvation (Soteriology) | ✅ Written |
| 8 | Doctrine of the Church (Ecclesiology) | ✅ Written |
| 9 | Doctrine of Angels (Angelology) | ✅ Written |
| 10 | Doctrine of Last Things (Eschatology) | ✅ Written |

---

## 🔶 PARTIALLY DONE

### New Testament Survey — 27 of 27 Full Survey Pages ✅

All 27 books have full survey pages in `content/nt/*.js` (completed 2026-12-21). Written from standard scholarship; Bible quotations still need checking against a printed ESV. Tracker: `md_files/nt_book_progress.md`.

---

### Theology Videos

10 video cards exist in the grid but **all currently point to the same placeholder YouTube link** (`LoL6T45NLWo`). The design and layout are complete.

**To fix:** Replace each card's YouTube video ID with the real video ID for that specific doctrine teaching.

---

## ⏳ PENDING (Not Yet Started)

### Bible Maps

- **Status:** Placeholder only — shows a quote and one sentence
- **Done 2026-12-21:** 13 public domain maps (Smith/Bartholomew atlas, 1915, via Wikimedia Commons) in `images/maps/`. **Still wanted:** Abraham's journey and Exodus route maps

### Bible Historical Photos

- **Status:** Placeholder only — shows a quote and one sentence  
- **Pending:** Add actual archaeological and historical images

---

## 📊 Progress Summary

| Section | Complete | Remaining | % Done |
|---------|----------|-----------|--------|
| OT Books (full surveys) | 39 | 0 | 100% |
| NT Books (full surveys) | 27 | 0 | 100% |
| Bible Doctrines | 10 / 10 | — | 100% |
| Theology Videos (real links) | 0 | 10 video IDs needed | Layout done |
| Audio Podcast episodes | 1 | As many as needed | Growing |
| Video Podcast | Working | Add videos via Admin | Working |
| Special Pages | 4 / 4 | — | 100% |
| Bible Maps | 13 | Done (Abraham and Exodus maps still wanted) | 100% |
| Bible Historical Photos | 0 | Needs content | 0% |

---

## 🚀 Recommended Next Steps (Priority Order)

1. **Review the NT survey pages** → check Bible quotations against a printed ESV
2. **Update Theology Videos** → replace the placeholder YouTube link with the real video ID for each of the 10 doctrine videos
3. **Add more Audio Podcast episodes** → drop `.wav`/`.mp3` files in `audio/` folder, add episode cards in `content/pages.js`
4. **Bible Maps** → add Abraham and Exodus route maps
5. **Bible Historical Photos** → add archaeological images

---

## 🛠 Technical Notes

- **Admin Panel:** Go to `index.html#admin` → add/edit/delete Video Podcast videos
- **Audio files:** Drop in `audio/` folder at project root, add episode card in `content/pages.js`
- **Analytics:** Firebase Realtime Database tracks page views, daily visits, pages visited, and countries
- **Google Analytics:** GA4 tag `G-8VJL1JF1HW` is wired in `index.html`
- **Visit Counter:** `counterapi.dev` API, falls back to localStorage
- **Form submissions:** `formsubmit.co/ajax/glorifyingalmightygod@gmail.com`
