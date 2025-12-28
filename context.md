# Project Context: Obscure / Non-Mainstream Search Engine (Searx-based)

## 1. Project Purpose

This project is a **personal, experimental search engine** built on top of **Searx / SearxNG**.

The core goal is to surface **non-mainstream, obscure, long-tail web pages** and intentionally **suppress results from dominant / popular websites**.

This is **not** a Google competitor.
This is a **serendipity-focused search tool** for discovering forgotten, independent, or niche content.

---

## 2. What This Project IS

- A **self-hosted SearxNG instance**
- Highly customized **engine selection, ranking, and filtering**
- Biased **against top / mainstream domains**
- Focused on **links + metadata only**
- Lightweight, low-storage, privacy-friendly
- Meant for **personal use or small-scale experimentation**

---

## 3. What This Project IS NOT

- ❌ A full web crawler indexing the entire web
- ❌ A big-data or ML-heavy search engine
- ❌ An SEO-optimized ranking system
- ❌ A commercial or monetized product
- ❌ A media-hosting platform (no images/videos stored)

---

## 4. Core Design Philosophy

### Anti-Mainstream Bias
Search results should:
- Prefer **less popular domains**
- Penalize:
  - Wikipedia
  - Reddit
  - Medium
  - Quora
  - Google / Bing dominated results
- Favor:
  - Personal blogs
  - Old HTML sites
  - Indie / hobbyist pages
  - Academic or niche resources

Popularity is treated as a **negative signal**, not a positive one.

---

## 5. Data & Storage Constraints

- No crawling by default
- No media storage
- No full-page HTML snapshots
- Store only:
  - URLs
  - Titles
  - Short snippets
  - Optional tags / metadata
- Keep disk usage minimal (MBs, not GBs)

---

## 6. Technical Stack

- **SearxNG** as the core engine
- Docker-based local deployment
- YAML-based configuration (`settings.yml`)
- Optional future integration:
  - Custom engine pointing to a small personal crawler API

---

## 7. Engine Strategy

### Preferred Engines
- Independent or non-Google-backed engines:
  - Mojeek
  - YaCy
  - Curlie (DMOZ-style directory)
  - Brave
  - Qwant

### Disabled / Penalized Engines
- Google
- Bing
- Yahoo
- Wikipedia

---

## 8. Domain Filtering Rules

The system should support:
- Hard domain blacklisting
- Easy extension of blocked domains list
- UI or config-based toggle for:
  - “Suppress popular sites”
  - “Independent engines only”

---

## 9. Ranking Intent (High-Level)

Ranking should favor:
- Lower inbound link popularity
- Deeper pages (not homepage-level content)
- Older or static HTML pages
- Domains with minimal SEO signals

Exact ranking math is **not critical** at this stage.
Heuristics are acceptable.

---

## 10. Future Extensions (Optional, Not Required)

- Plug-in a **small custom crawler** that:
  - Indexes niche sites only
  - Stores links + metadata
  - Exposes a simple search API
- Add UI modes:
  - “Obscure Mode”
  - “Old Web Mode”
  - “No Social Media Mode”

These are **future ideas**, not MVP requirements.

---

## 11. Success Criteria

The project is successful if:
- Search results are noticeably different from Google
- Mainstream domains rarely appear
- Small, obscure sites are consistently surfaced
- System remains lightweight and understandable

---

## 12. Target User

- A single technically curious user
- Interested in:
  - Internet archaeology
  - Independent web
  - Non-algorithmic discovery
- Not concerned with speed, ads, or monetization

---

## 13. Guiding Principle (Summary)

> This project prioritizes **interesting results over popular results**.

If a design choice increases obscurity, diversity, or serendipity,
it is probably the correct choice.
