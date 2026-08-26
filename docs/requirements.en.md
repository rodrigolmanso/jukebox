# AI-Powered Jukebox + Karaoke (Videoke) — Requirements Document

> Version 0.1 — 2026-08-26 · [Versão em português](./requirements.pt-BR.md)

## 1. Product vision

A platform that blends a **social jukebox** with **AI-powered karaoke (videoke)**:

- The user picks a song from the catalog (or suggests one from their favorite streaming app).
- AI separates the vocal channel from the instrumental, generating the karaoke version on demand.
- The system displays **synchronized lyrics** and **scores the singing** in real time, evaluating **pitch (intonation)** and **rhythm (timing)**.
- In jukebox mode, a collaborative queue controls what plays at the party or venue.

**Hybrid model**: the product starts B2C (home and parties) and evolves to B2B (bars, restaurants, event venues), where recurring revenue and microtransaction potential is highest.

**Value proposition**:
- For end users: any song becomes karaoke with fun, competitive scoring — no dependence on the limited catalogs of traditional karaoke systems.
- For venues: entertainment that increases dwell time and consumption, with queue management, integrated monetization, and copyright compliance (ECAD in Brazil / local PROs elsewhere).

## 2. Personas and scenarios

| Persona | Scenario |
|---|---|
| **Casual singer** | At home, picks a song, sings with lyrics on the TV, and competes with friends on the scoreboard. |
| **Party host** | Creates a "party session"; guests join via QR code, suggest songs, and vote on the queue. |
| **Bar owner** | Subscribes to the B2B plan; the big screen runs videoke, customers pay to skip the queue or dedicate songs; receives play reports for the PRO (ECAD). |
| **Bar customer** | Scans the QR code at the table, suggests a song from Spotify/Deezer, joins the singing queue, and follows their score on the big screen. |

## 3. Functional requirements

### 3.1 Catalog & Jukebox

- **FR-01** — In-house song catalog with metadata (title, artist, album, ISRC, genre, language, duration, artwork) and filtered search.
- **FR-02** — Song suggestions from streaming apps — Deezer, YouTube Music, Spotify, Amazon Music — via search/metadata APIs and deeplinks. *Legal note: these APIs allow search and metadata, but **not** full-audio playback outside their own apps (see §7).*
- **FR-03** — Collaborative queue: any session participant can suggest; the queue is ordered by voting and/or paid priority.
- **FR-04** — Session join via QR code (party or venue table), frictionless (optional login for guests).
- **FR-05** — Curation: themed playlists, weekly top charts, personalized recommendations based on history.
- **FR-06** — Track ingestion: pipeline that receives licensed audio, extracts metadata, runs vocal separation and lyric alignment, and publishes to the catalog.

### 3.2 Videoke (AI karaoke)

- **FR-10** — **Vocal/instrumental separation** via a source-separation model (Demucs or equivalent), executed on demand at first request and **cached** (processed once per song).
- **FR-11** — **Word-level synchronized lyrics** (karaoke style): lyrics obtained from licensed providers (e.g., Musixmatch/LyricFind) + **forced alignment** of the text with the separated vocal audio to generate per-word timestamps.
- **FR-12** — **Real-time singing score**, computed on-device:
  - *Pitch*: user's voice pitch extraction (CREPE or optimized autocorrelation) compared against the precomputed reference *pitch track* of the original vocal.
  - *Rhythm*: alignment of sung onsets/syllables against the lyric timestamps.
  - Final score combining pitch + timing, with combo multipliers, stars, and live visual feedback (SingStar-style pitch bar).
- **FR-13** — Game modes: solo, duet (2 mics/phones), battle (same song, compared scores), and party mode (session ranking).
- **FR-14** — Mix control during performance: original guide-vocal volume (0–100%), key (±6 semitone transposition), and tempo.
- **FR-15** — Performance recording (audio, optionally video) with explicit consent, for replay and sharing.

### 3.3 TV / big-screen mode

- **FR-20** — Dedicated screen (fullscreen web or TV app) showing: synchronized lyrics, background video/visuals, pitch bar, scoreboard, and upcoming queue.
- **FR-21** — Phone-to-TV pairing via QR code; the phone acts as remote control and microphone.
- **FR-22** — Ad slots on the big screen between songs (see §4).

### 3.4 Accounts & sessions

- **FR-30** — Sign-up/login (email, Google, Apple) and profile with avatar, performance history, and stats.
- **FR-31** — Party sessions: host creates and sets rules (voting, per-person limits); guests join without an account (guest mode) or logged in.
- **FR-32** — Venue profiles (B2B): multiple rooms/screens, staff with roles (manager, operator).

### 3.5 Billing

- **FR-40** — B2C plans: **Free** (ads, partial catalog, N songs/day) and **Premium** (monthly/annual subscription: no ads, full catalog, recordings, advanced stats).
- **FR-41** — B2B plans: monthly license per venue (per screen/room), including dashboard and copyright reports.
- **FR-42** — Microtransactions: consumable credits for queue skipping, on-screen dedications, priority picks, etc.
- **FR-43** — Payment integration: Stripe (web/B2B) + In-App Purchase (Apple/Google) on mobile; invoices for B2B.
- **FR-44** — Subscription management: upgrade/downgrade, cancellation, trial, dunning (failed-payment recovery).

### 3.6 Copyright

- **FR-50** — **Immutable play log**: every playback records the song (ISRC/ISWC), timestamp, context (B2C or venue X), and played duration. Append-only storage with audit trail.
- **FR-51** — Exportable play reports (CSV/spreadsheet) in the format required by **ECAD** (Brazil) and equivalent PROs in other countries, by period and by venue.
- **FR-52** — License-aware catalog management: each track linked to its licensing source; automatic blocking of tracks with expired licenses; takedown flow.
- **FR-53** — Consent and rights over user recordings (the recorded performance belongs to the user; the underlying work remains with rights holders).

## 4. Monetization

### 4.1 Ads (Free tier and big screen)

- Banner and interstitial ads in the app (free tier).
- **Audio/video ads between songs** — a natural pause with high audience attention.
- Big screen: "the next song is brought to you by..." card and sponsored footer during the queue.
- **Venue-local ads** (B2B upsell): the bar sells its own screen space (drink promos, menu) — the app charges for the feature.

### 4.2 Subscriptions

- B2C Premium (no ads, full catalog, recordings, unlimited key/tempo control, stats).
- Family/party plan (up to N accounts or unlimited sessions).
- B2B per screen/room with pricing tiers by venue size.

### 4.3 Microtransactions

- **Paid queue skip** (dynamic: price rises with queue length).
- **Dedications** displayed on the big screen ("Happy birthday, Ana! 🎉").
- Song credits in B2B jukebox mode (the classic jukebox "coin", digital).
- Cosmetics: player themes, avatars, scoreboard frames.

### 4.4 Additional B2B revenue

- Commission on microtransactions made inside the venue.
- Analytics dashboard for the owner (peak hours, most-requested songs, revenue generated) — paid advanced tier.
- Karaoke championships/leagues with paid entry and sponsorship.

### 4.5 Growth/virality

- Sharing of performance clips (with app watermark) to social networks.
- Public weekly rankings by city/song; challenges between friends.
- Referral program (credits per invite).

## 5. Non-functional requirements

- **NFR-01 Latency**: scoring runs **on-device** (WebAudio/native audio) against the precomputed pitch track; capture-to-analysis latency < 50 ms; no network dependency during a performance.
- **NFR-02 AI cost**: each song is processed **exactly once** (separation + alignment + pitch track) and cached in object storage; target cost < US$ 0.05/track on spot GPUs.
- **NFR-03 Availability**: 99.5% for the session/queue service; graceful degradation (partial offline mode in the app with downloaded tracks — premium).
- **NFR-04 Privacy (LGPD/GDPR)**: voice recordings are personal data — explicit consent, configurable retention, deletion on request; extra care with minors' data.
- **NFR-05 Scalability**: AI workers autoscale from a job queue; Friday/Saturday night peaks (bar usage pattern).
- **NFR-06 Security**: payments via PCI-compliant providers (no card storage); catalog audio served with signed URLs and light DRM to prevent extraction.
- **NFR-07 Accessibility & i18n**: pt-BR and en UI at launch; lyrics in any language; color-blind mode for the pitch bar.

## 6. Proposed architecture (high level)

```
┌─────────────┐  ┌──────────────┐  ┌─────────────┐
│  PWA (Next) │  │ Mobile (RN/  │  │ TV / Screen │
│  jukebox +  │  │ Expo) mic +  │  │ (fullscreen │
│  videoke    │  │ scoring      │  │  web)       │
└──────┬──────┘  └──────┬───────┘  └──────┬──────┘
       │  realtime (queue, scoreboard)    │
       └──────────┬───────────────────────┘
            ┌─────▼──────┐      ┌────────────────┐
            │  Core API   │─────▶│ Billing (Stripe│
            │ (Node/Next) │      │  + store IAP)  │
            └─────┬──────┘      └────────────────┘
        ┌─────────┼──────────────┐
  ┌─────▼────┐ ┌──▼─────────┐ ┌──▼────────────┐
  │ Postgres │ │ Job queue  │ │ Object storage │
  │ catalog, │ │ (AI        │ │ audio, stems,  │
  │ users,   │ │  pipeline) │ │ pitch tracks,  │
  │ play log │ └──┬─────────┘ │ .lrc lyrics    │
  └──────────┘    │           └────────────────┘
            ┌─────▼─────────────────┐
            │ GPU workers:          │
            │ 1. Demucs (stems)     │
            │ 2. Forced alignment   │
            │    (lyrics→timestamps)│
            │ 3. Pitch track (CREPE)│
            └───────────────────────┘
```

Key points:

- **Asynchronous AI pipeline**: when a track enters the catalog (or on first request), it goes through separation (Demucs) → lyric alignment → reference pitch-track extraction. Results are cached; playback is always served from cache.
- **Client-side scoring**: the app downloads `instrumental + synced lyrics + pitch track` and captures/analyzes the microphone locally, sending only score/telemetry — eliminating network latency and real-time server cost.
- **Realtime** (queue, voting, live scoreboard): WebSockets on the backend (Vercel Functions with Fluid Compute support WebSockets) or a dedicated realtime service.
- **Play log**: append-only Postgres table + periodic export for PRO (ECAD) reports.

## 7. Risks and legal considerations

| Risk | Impact | Mitigation |
|---|---|---|
| **Catalog licensing**: reproducing recordings requires licenses from rights holders (labels/publishers) in addition to public-performance fees (ECAD/PROs). Creating a karaoke version is a **derivative work** — may require a specific license. | High (blocking) | Start with a catalog licensed via karaoke aggregators/distributors; consult an IP lawyer before launch; ECAD covers public performance, not reproduction/derivation. |
| **Streaming APIs**: Spotify/Deezer/YT Music **do not allow** full-audio playback outside their own apps. | High | Use their APIs only for search/metadata/previews and deeplinks; videoke playback always uses the licensed in-house catalog. |
| **Vocal separation quality** varies by genre/mix. | Medium | Pipeline with automatic quality metric; fallback to official instrumental versions when available. |
| **GPU cost** during ingestion peaks. | Medium | Aggressive caching, batch processing on spot instances, demand-based prioritization. |
| **Browser microphone latency** (PWA) can hurt scoring. | Medium | Automatic per-device offset calibration; native app as the premium precision path. |
| **LGPD/GDPR** on voice recordings. | Medium | Explicit consent, minimal retention, deletion on request. |

## 8. Roadmap by phase

| Phase | Scope | Exit criterion |
|---|---|---|
| **P0 — Validation** | Requirements (this doc), legal validation of licensing, AI pipeline prototype (separation + alignment + scoring) with ~20 songs. | Pipeline produces playable karaoke with a reliable score. |
| **P1 — B2C Videoke MVP** | PWA: initial catalog, karaoke player with synced lyrics, solo scoring, accounts. | Users complete songs and return (D7 retention). |
| **P2 — Social jukebox** | Party sessions, QR code, voting queue, TV/big-screen mode, duet/battle, streaming-API suggestions. | Stable multi-user sessions; party NPS. |
| **P3 — Monetization** | Billing (free/premium, Stripe + IAP), ads (in-app and between songs), microtransactions (queue skip, dedications). | Recurring revenue; free→premium conversion. |
| **P4 — B2B** | Venue plans, dashboard, local ads, ECAD reports, native mobile for precision scoring. | First paying venues; PRO report accepted. |

## 9. Success metrics

- **Product**: songs sung per session, D1/D7/D30 retention, average party-session duration, song completion rate.
- **AI**: lyric alignment accuracy (< 200 ms/word error), score correlation with human judgment, share of tracks with approved separation quality.
- **Revenue**: free→premium conversion, ARPU, revenue per venue/month, ad revenue per thousand songs (between-song eCPM).
- **B2B**: venue churn, microtransaction revenue per venue, customer dwell time on karaoke nights.
