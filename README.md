# Hassan El-Tahan

**I build small, complete web tools for Arabic speakers.** Each one solves a problem I actually hit while studying, and each one is live and open source.

ببني أدوات ويب صغيرة كاملة بالعربي: كل واحدة بتحل مشكلة حقيقية، وكلها شغالة على النت ومفتوحة المصدر.

**[The whole portfolio, in one page →](https://mohaedgom3a09p-art.github.io/)**

## What I have shipped

| | Project | What it does | Try it |
| --- | --- | --- | --- |
| 1 | **qasir** | Link shortener with click analytics: referrer, device and browser on every click. Cloudflare Workers and KV, with a Flask build for local use. | [Open](https://qasir.mohaedgom3a09p.workers.dev) |
| 2 | **baheth** | Arabic search across lecture PDFs and photos of the board. Normalises the five spellings of an Arabic word, and keeps a map back to the original text so the hit is highlighted exactly where it sits. | [Open](https://mohaedgom3a09p-art.github.io/baheth/) |
| 3 | **khazna** | Encrypts any file in the browser. PBKDF2 at 600,000 iterations, AES-256-GCM per chunk, every chunk bound to the header and its index, and the container documented down to the byte. | [Open](https://mohaedgom3a09p-art.github.io/khazna/) |
| 4 | **muqarin** | Similarity checker for student submissions, in Arabic text and in code. Folds spelling variants, strips comments, canonicalises identifiers, scores by containment. | [Open](https://mohaedgom3a09p-art.github.io/muqarin/) |
| 5 | **jadwal** | Weekly timetable generator. No room double-booked, no teacher in two places, capacity and lab rules respected, plus a report on the rooms nobody used. | [Open](https://mohaedgom3a09p-art.github.io/jadwal/) |
| 6 | **fahem** | Upload a lecture PDF: it explains it in plain Egyptian Arabic, writes questions on the same content, then marks your answers and says what you missed. | [Open](https://mohaedgom3a09p-art.github.io/fahem/) |
| 7 | **mudhakkira** | Records a lecture, turns speech into a timestamped transcript, then builds a summary, the key terms and questions. The default path makes no network request at all. | [Open](https://mohaedgom3a09p-art.github.io/mudhakkira/) |
| 8 | **kashkool** | Offline lecture library, course by course, with what is done and what needs revision. Works with no connection. | [Open](https://mohaedgom3a09p-art.github.io/kashkool/) |

## How I work

- **Arabic first.** Most software treats Arabic as an afterthought. Normalisation, right-to-left layout and Egyptian Arabic copy are the starting point here, not a translation layer.
- **Finished, not demoed.** Every project above has tests, a README that explains the trade-offs, and a live URL. Where a project has a limit, it is written down.
- **On the device where it can be.** Encryption, similarity checking, search and summarisation all run in the browser. No upload, no account, no server holding the data.

Every project is open source. Pick one and open it.
