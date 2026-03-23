# Year of Devotion 🙏

**The largest open-source collection of Indian devotional, cultural, and spiritual content — structured for the modern web.**

> From mantras to lok geet, from Gita to Panchtantra, from Sanskrit subhashitani to Malwi folk songs — one ecosystem, many apps, infinite devotion.

---

## Vision

Build a massive, structured, multilingual devotional content ecosystem that powers:
- A flagship **Year of Devotion** website (SEO-first, ad-monetized)
- A family of **niche apps** (Subhashitani, Gita, Panchang, Panchtantra, etc.)
- One **super app** that bundles everything (freemium + ads)
- A **content API** that other developers can build on

## Why This Will Win

1. **Content is fragmented** — Stotranidhi, Shlokam, DrikPanchang each do one thing. Nobody owns the full stack.
2. **Regional languages are underserved** — Malwi, Bundeli, Mewadi, Marwari lok geet and bhajans have ZERO structured digital presence.
3. **SEO goldmine** — Millions search for mantras, stotras, panchang daily. Featured Snippets are wide open for structured content.
4. **Cultural preservation** — This is not just business. It's archiving living traditions before they're lost.

---

## Content Verticals

| Vertical | Description | App Name (proposed) |
|----------|-------------|---------------------|
| **Mantras & Stotras** | Daily prayers, deity-specific stotras, aarti | DevaBhakti |
| **Subhashitani** | Sanskrit wisdom verses with meaning | Subhashitam |
| **Bhagavad Gita** | All 18 chapters, multiple translations, commentary | GitaPath |
| **Upanishads** | Major & minor Upanishads, structured | UpanishadVani |
| **Vedas** | Rig, Yajur, Sama, Atharva — hymns & commentary | VedaVani |
| **Panchang** | Daily tithi, nakshatra, muhurat, festivals | DailyPanchang |
| **Panchtantra** | Stories with morals, illustrated | PanchtantraKatha |
| **Jatak Katha** | Buddhist birth stories, illustrated | JatakKatha |
| **Riti Riwaz** | Regional customs, rituals, ceremonies | Riti |
| **Lok Geet & Bhajans** | Regional folk songs & devotional music | LokSwar |
| **Ramayana & Mahabharata** | Structured epics with regional versions | KathaVaibhav |
| **Chalisa Collection** | Hanuman Chalisa, Shiv Chalisa, etc. | ChalisaPath |

### Regional Language Coverage (Phase 2+)

| Region | Language/Boli | Content Focus |
|--------|---------------|---------------|
| Malwa | Malwi | Lok geet, bhajans, wedding songs |
| Bundelkhand | Bundeli | Folk traditions, Alha-Udal |
| Mewar | Mewadi | Rajput traditions, devotional songs |
| Marwar | Marwari | Pabuji ki phad, folk ballads |
| Bhojpur | Bhojpuri | Chhath geet, Nirgun bhajans |
| Awadh | Awadhi | Ramcharitmanas traditions, kajri |
| Braj | Braj Bhasha | Krishna leela, rasiya |

---

## Architecture

```
yearofdevotion/
├── content/                    # The gold — all structured content
│   ├── mantras/               # YAML/MDX files per mantra
│   ├── stotras/
│   ├── subhashitani/
│   ├── gita/
│   ├── panchang/
│   ├── panchtantra/
│   ├── lok-geet/
│   ├── riti-riwaz/
│   └── ...
├── packages/
│   ├── content-api/           # Shared content access layer
│   ├── ui/                    # Shared component library
│   └── seo/                   # Structured data, meta, sitemap generators
├── apps/
│   ├── web/                   # Main Year of Devotion website (Next.js)
│   ├── subhashitam/           # Standalone subhashitani app
│   ├── gita-path/             # Standalone Gita app
│   ├── daily-panchang/        # Standalone Panchang app
│   ├── riti/                  # Regional customs app
│   ├── lok-swar/              # Folk songs app
│   └── super-app/             # The unified super app
├── scrapers/                  # Web scrapers for content collection
│   ├── stotranidhi/
│   ├── shlokam/
│   ├── drikpanchang/
│   ├── sanskrit-documents/
│   └── ...
├── scripts/                   # Content processing, validation
└── infra/                     # Deployment, CDN, analytics
```

### Tech Stack

- **Monorepo**: Turborepo
- **Web**: Next.js 15 (App Router, SSG for SEO)
- **Mobile**: React Native / Expo (shared UI)
- **Content**: MDX + YAML frontmatter (git-based CMS)
- **API**: tRPC or REST (for apps + third-party)
- **Search**: Algolia or Meilisearch (multi-script search)
- **Hosting**: Vercel (web) + Cloudflare (CDN for content)
- **Analytics**: Plausible / PostHog
- **Monetization**: Google AdSense, in-app purchases, premium subscriptions

---

## Revenue Model

### Free Tier (Ad-supported)
- Full access to all content with ads
- Basic panchang, daily mantra, featured stotra

### Premium Tier (₹99-299/month or ₹999-2499/year)
- Ad-free experience
- Offline downloads
- Audio recitations (AI-generated + human)
- Advanced panchang with personalized muhurat
- Regional content deep-dives
- Bookmarks, notes, custom collections

### Super App Bundle
- One subscription unlocks ALL niche apps
- Family plan option
- Priority access to new content

### Additional Revenue
- Affiliate: Puja samagri, books, spiritual retreat bookings
- API licensing: Other apps pay for structured content access
- Sponsored content: Temples, spiritual organizations
- Print-on-demand: Subhashitani posters, Gita verses wall art

---

## Google Featured Snippets (GFA) Strategy

### Why This Is a GFA Unlock

**High-intent queries with poor current answers:**
- "Hanuman Chalisa meaning in English" — 1M+ monthly searches
- "Today's panchang" — 500K+ daily searches
- "Gayatri mantra meaning" — 300K+ monthly
- "Subhashitani in Sanskrit with meaning" — underserved, zero good results
- "Malwi folk songs lyrics" — literally zero structured results
- Regional festival dates, muhurat timings — fragmented across sites

**Structured data advantage:**
- Schema.org markup for every piece of content
- FAQ schema for meaning/explanation queries
- HowTo schema for rituals and riti-riwaz
- Speakable schema for mantras (voice search!)
- Multi-language hreflang tags

**Content format for snippets:**
- Every mantra/stotra page: Sanskrit → Transliteration → Word-by-word → Full meaning → Benefits
- This exact structure is what Google pulls into Featured Snippets
- Table format for panchang data = instant table snippet capture
- List format for "types of" queries = list snippet capture

**Verdict: YES, this is a massive GFA unlock.** The devotional content space is:
1. High volume (millions of daily searches)
2. Poorly structured (most sites are old, no schema markup)
3. Language-fragmented (no single source covers Hindi + English + regional)
4. Zero competition for regional boli content

---

## Phased Rollout

### Phase 1: Foundation (Weeks 1-4)
- [ ] Set up monorepo with Turborepo
- [ ] Build content schema (YAML/MDX structure)
- [ ] Scrape & structure: Mantras, Stotras, Chalisa collection
- [ ] Launch web MVP with 100+ stotras, 50+ mantras
- [ ] SEO foundation: sitemap, structured data, meta tags
- [ ] Start with Alok's own daily prayers as seed content

### Phase 2: Content Explosion (Weeks 5-12)
- [ ] Scrape & structure: Gita (all 18 chapters), Subhashitani
- [ ] Add Panchang engine (API-driven daily data)
- [ ] Launch standalone apps: Subhashitam, GitaPath, DailyPanchang
- [ ] Begin Panchtantra & Jatak Katha collection
- [ ] Hindi + English + Sanskrit trilingual support

### Phase 3: Regional & Cultural (Weeks 13-20)
- [ ] Launch Riti app (regional customs database)
- [ ] Begin lok geet collection: Malwi, Bundeli, Braj first
- [ ] Audio content: AI-generated recitations
- [ ] Community contributions system

### Phase 4: Super App & Monetization (Weeks 21-30)
- [ ] Launch super app (unified experience)
- [ ] Premium tier with ad-free + offline
- [ ] API for third-party developers
- [ ] Affiliate partnerships (puja samagri, books)

### Phase 5: Scale (Ongoing)
- [ ] Expand to all regional languages
- [ ] Upanishads, Vedas deep content
- [ ] AI-powered features: personalized puja recommendations, voice-guided meditation
- [ ] Print-on-demand merchandise
- [ ] Temple partnerships

---

## Content Sourcing Strategy

### Open Sources (Public Domain)
- [Shlokam.org](https://shlokam.org) — Sanskrit texts with translations
- [StotraNidhi](https://stotranidhi.com) — Extensive stotra collection
- [Sanskrit Documents](https://sanskritdocuments.org) — Largest Sanskrit text archive
- [Wikisource Sanskrit](https://sa.wikisource.org) — Public domain texts
- [DrikPanchang](https://www.drikpanchang.com) — Panchang calculations

### Original Content
- Alok's daily prayer collection (seed content)
- Regional folk songs from field recordings
- Community-contributed translations
- AI-assisted transliterations and meanings

### Legal Note
- All scraped content must respect robots.txt and terms of service
- Sanskrit texts are public domain (ancient texts, no copyright)
- Modern translations may have copyright — create original translations
- Folk songs: document oral traditions with attribution

---

## Competition Analysis

| Competitor | Strength | Weakness | Our Edge |
|-----------|----------|----------|----------|
| DrikPanchang | Best panchang | Only panchang, no stotras | Full ecosystem |
| StotraNidhi | Large stotra DB | Poor UX, no API, single language | Modern UX + multi-lang |
| myBhakti | Good app UX | Limited content, no regional | Deep regional coverage |
| Shlokam | Good translations | Academic feel, no mobile app | Consumer-friendly + apps |
| Ved Puran | Broad content | Terrible UX, ad-heavy | Clean, fast, structured |

---

## Metrics for Success

- **Month 1**: 100+ content pages live, 1K organic visits/day
- **Month 3**: 1000+ pages, 10K visits/day, first ad revenue
- **Month 6**: 5000+ pages, 50K visits/day, ₹50K/month revenue
- **Month 12**: 20K+ pages, 200K visits/day, ₹5L/month revenue
- **Year 2**: Super app launched, 100K+ downloads, ₹15L/month

---

*Built with devotion by [Al Empire](https://github.com/FriendWhoCodes) 🙏*
