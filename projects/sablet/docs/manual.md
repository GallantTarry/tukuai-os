# Sablet · User Manual & Architecture Guide

> *An anonymous reading room curated by a silent black cat.*
>
> - **Live Reading Room**: https://sablet.土块.art (https://sablet.xn--udsye.art)
> - **Project Showcase**: https://xn--udsye.art/projects/sablet/
> - **Open Source Repository**: https://github.com/GallantTarry/sablet
> - **Author**: TuKuai (土块 / GallantTarry)

---

## 1. Philosophy & Design Constraints

Sablet is **not** a dating service, **not** a love-letter courier, and **not** a noisy drifting-bottle social feed. It is a quiet, classical **anonymous reading room** governed by three deliberate constraints:

1. **Wholly Anonymous & One-Way** — No registration, no profiles, no likes, no comments, no replies, and no sender trail. Stripping away social incentives leaves only unperformed human prose.
2. **Permanent Pages, Quietly Curated** — Notes never self-destruct or expire. Every sincere page rests under the eaves until the black cat carries it over the rooftops to an unnamed stranger's desk.
3. **Unrestricted Writing, Tasteful Self-Defense** — Visitors write freely without templates or keyword warnings. On submission, an open-source AI model sniffs each sealed page once: distilling 2–3 poetic lowercase English tags, and quietly swallowing pure hostility, spam, or prompt-injection attempts before they ever enter the database.

---

## 2. How to Use Sablet

### Reading — *Scents on the Wind*
- **Summon at Random**: Tap the black cat to fetch an unread stray page from the archive.
- **Follow a Scent**: Select one of the 6–8 floating italic tags beneath the cat to guide its search, or click **Turn the Wind** to refresh the breeze. If you have read every note under a quiet tag, the cat seamlessly falls back to the wider archive.
- **Unseal & Read**: When the cat returns with a heart-sealed pink envelope, tap the crimson wax seal or slide horizontally across the fold. The cat's distilled tags bloom cleanly above the envelope before the letter unfolds in fine-press typography (`Cinzel`, `Cormorant Garamond`, `EB Garamond`).
- **Keep or Set Aside**: Save moving pages into your browser-local **Personal Folio** (`localStorage`, exportable as `.txt`) or discreetly tap **Set Aside** if a page feels out of place.

### Writing — *Leave a Page*
- Open the writing desk and compose between 15 and 3,000 characters. Drafts are automatically preserved locally while you write.
- Click **Seal for the Cat** to fold and release your page into the world. No tracking, no reply thread, no vanity metrics.

---

## 3. Edge Architecture & Self-Maintenance

Sablet runs on a single **Cloudflare Worker** serving both static assets and same-origin `/api/*` endpoints (`run_worker_first: ["/api/*"]`), backed by **Cloudflare D1 (SQLite)** and **Cloudflare Workers AI**.

### Core Mechanisms
- **Single-Call Open-Source AI Sniffing**: Invoked strictly once per submission (zero AI cost on reads). Uses `@cf/zai-org/glm-4.7-flash` (`chat_template_kwargs: { enable_thinking: false }`, ~2.5 Neurons/note) with automatic fallback to `@cf/google/gemma-4-26b-a4b-it` (`reasoning_effort: "none"`) and a deterministic rule safety net.
- **Prompt-Injection Fence & Shadow-Drop ("Halfway Swallow")**: User text is isolated inside `<letter>...</letter>`. Pure abuse, spam, or injection attempts are silently dropped without writing to D1 while returning an identical `{ "ok": true }` response so trolls receive zero adversarial feedback.
- **Organic Tag Convergence**: Each sniffing request includes the top 25 active tags from `tags_summary`, encouraging the cat to reuse fitting tags while freely coining new poetic impressions.
- **O(1) Indexed Random Fetch (`rand_key`)**: Every published note is assigned a uniform float `rand_key ∈ [0, 1)` indexed on `(status, rand_key)` and `(tag, rand_key)`, eliminating full-table `ORDER BY RANDOM()` scans.
- **Privacy-Preserving Abuse Prevention**: Client IPs are SHA-256 hashed in memory (zero raw IPs stored) for lightweight rate limits (15s cooldown, 12 notes/hr, auto-pruned after 2h) and deduplicated community self-cleansing (3 distinct readers auto-hide a page).

---

## 4. API Reference

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/api/health` | `GET` | Lightweight health check |
| `/api/tags` | `GET` | Returns 6–8 mixed popular/recent scent tags and total archive count |
| `/api/letters` | `POST` | Validates, rate-limits, sniffs via Workers AI, and publishes or silently swallows a note |
| `/api/fetch` | `POST` | Fetches one unseen page matching an optional `tag`, with seamless fallback |
| `/api/report` | `POST` | Records a deduplicated reader flag; auto-hides the page at 3 unique reports |

---

## 5. Free-Tier Capacity Profile ($0/month)

| Resource | Cloudflare Free Quota | Sablet Footprint | Estimated Capacity |
| :--- | :--- | :--- | :--- |
| **Static Assets** | Edge-cached, unlimited | 0 Worker calls | Practically unlimited |
| **Workers API** | 100,000 reqs / day | ~5 API calls / visitor | **~15,000–20,000 DAU** |
| **Workers AI** | 10,000 Neurons / day | ~2.5 Neurons / new note (0 for reads) | **~3,500–4,000 new notes / day** |
| **D1 Row Reads** | 5,000,000 rows / day | ~29 rows / tag load · ~2–10 / fetch | **~50,000–100,000+ DAU** |
| **D1 Storage** | 500 MB / database | ~1.5–2 KB / note + indexes | **~200,000–300,000 permanent pages** |

---

## 6. 中文简介 · 创作初衷与免维护设计

**Sablet（黑缄 / 无名阅览室）** 是一座由沉默黑猫策展的陌生人无名阅览室：

- **不是恋爱工具，也不是漂流瓶**：全程匿名、不可回信、无个人主页、无点赞评论，文章永不焚毁，只随缘由黑猫衔给另一端的陌生人阅读。
- **自由写作 + 开源 AI 守门**：写信不设限，但在寄出瞬间由 Cloudflare Workers AI 托管的开源模型轻嗅一次——自动提炼 2～3 个克制而有画面感的英文意象标签，并把纯粹骂街、广告或提示词注入在半路上**静默吃掉**（不入库、前台无对抗提示）。
- **零维护边缘架构**：单 Cloudflare Worker 同时托管静态资源与同源 `/api/*` 接口，配合 `O(1)` `rand_key` 索引化 D1 数据库与 IP 哈希限流/3 人去重自净机制，免费额度下即可长期免运维稳定运行。
