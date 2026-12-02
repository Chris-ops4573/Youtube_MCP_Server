# Design Document

The design of the YouTube Video Intelligence MCP Server in one document: the system architecture, the main design choices, and the UML and ER diagrams. This page is the overview. Each part has a detailed note, and every design choice has an ADR. Requirements are in [[Requirements]]; requirement to code to test is in [[Traceability]].

Detailed notes: [[Architecture]], [[Design Components]], [[Design Classes]], [[Design Sequences]], [[Design Data]]. Viva summary: [[Architecture Overview]]. Code walkthrough: [[Codebase Guide]].

## 1. Purpose and scope
A local MCP server. An AI client (Claude and similar) starts it and calls its tools. The server answers from the official YouTube Data API v3, using an API key for public data and the user's Google login for the user's own data. It never writes to a user's account without a person's confirmation, and then only to create a private playlist. Out of scope by decision: transcripts, watch history (YouTube does not share it), scraping, HTTP transport. See [[ADR-009 Stdio transport only]] and [[ADR-011 Metadata only, no transcripts]].

## 2. System architecture

### 2.1 Context
```mermaid
flowchart LR
  user["Person"] --> client["AI client (Claude Code, Claude Desktop)"]
  client <-->|"MCP over stdio"| server["ytmcp server"]
  server -->|"API key: public data"| yt["YouTube Data API v3"]
  server -->|"login: the user's own data and one write"| yt
  server --> db[("SQLite file: cache, quota count, proposals")]
  server --> keyring["OS keyring: Google login token"]
  server <-->|"sign-in redirect"| google["Google OAuth"]
  user -.->|"terminal: auth login, playlist confirm"| cli["ytmcp command line"]
  cli --> db
  cli --> keyring
```

### 2.2 Layers
Imports only point down ([[ADR-015 Simple module layout and one-way imports]]). That is the main design rule: any layer can be understood without reading the layers above it.

```mermaid
flowchart TD
  entry["1. Entry points: server.py, cli.py"] --> mid["2. config.py (wiring), tools.py (what the AI sees)"]
  mid --> svc["3. services: one file per feature"]
  svc --> logic["4. similarity, playlist_planner, proposals, quota, providers, auth"]
  logic --> db["5. database.py: the only SQL"]
  logic --> base["6. models, errors, ids, durations"]
  db --> base
```

| Layer | Responsibility | Files |
|---|---|---|
| 1 Entry points | Register the tools, ask the person, run the commands | `src/ytmcp/server.py`, `src/ytmcp/cli.py` |
| 2 Wiring and tools | Build the objects; check arguments and format results and errors | `src/ytmcp/config.py`, `src/ytmcp/tools.py` |
| 3 Services | The ordered steps of one feature | `src/ytmcp/services/` |
| 4 Logic and access | Scoring and rules (pure); all YouTube and Google access | `src/ytmcp/similarity.py`, `src/ytmcp/playlist_planner.py`, `src/ytmcp/proposals.py`, `src/ytmcp/quota.py`, `src/ytmcp/providers/`, `src/ytmcp/auth/` |
| 5 Storage | One SQLite file | `src/ytmcp/database.py` |
| 6 Basics | Plain data, errors with codes, parsing | `src/ytmcp/models.py`, `src/ytmcp/errors.py`, `src/ytmcp/ids.py`, `src/ytmcp/durations.py` |

### 2.3 Features and tools
| Requirement | Tool | Service | Note |
|---|---|---|---|
| FR-1 similar videos | `find_similar_videos`, `describe_video` | `src/ytmcp/services/similar_videos.py` | [[Similarity]] |
| FR-2 similar channels | `find_similar_channels` | `src/ytmcp/services/similar_channels.py` | [[Channels]] |
| FR-3 recommendations | `recommend_videos` | `src/ytmcp/services/recommendations.py` | [[Recommendations]] |
| FR-4 engagement analysis | `analyze_engagement` | `src/ytmcp/services/engagement.py` | [[Engagement]] |
| FR-5 playlists | `propose_playlist`, `create_playlist` | `src/ytmcp/services/playlists.py` | [[Playlist]] |
| FR-6 sign-in | `python -m ytmcp auth ...` | `src/ytmcp/auth/service.py` | [[Auth]] |
| FR-7 quota and cache | every tool | `src/ytmcp/quota.py`, `src/ytmcp/providers/caching.py` | [[Quota]], [[Cache]] |

## 3. Key design decisions
| Decision | Why | ADR |
|---|---|---|
| All YouTube access goes through two interfaces: `VideoProvider` (API key) and `AccountProvider` (login) | Services never see HTTP, so tests use fakes, and a public-data feature cannot touch the account | [[ADR-001 Provider interface]], [[ADR-016 One AccountProvider for the signed-in user]] |
| Similarity is computed locally from metadata (TF-IDF plus tags, category, language, channel, length) | YouTube has no "related" endpoint; scores are explainable and deterministic | [[ADR-002 Metadata similarity]] |
| Errors have a stable code, message and remediation | The AI client can act on a failure without seeing a stack trace | [[ADR-003 Structured errors]] |
| Reads use an API key, with retries | Simple and enough for public data | [[ADR-004 Live provider with API key]] |
| One SQLite file for cache, quota count and proposals | Survives restarts, no server to run | [[ADR-005 SQLite cache]] |
| Channels are found through a video search, and the name is not scored | Channel search matches names, not content | [[ADR-006 Channel candidates and uploads]], [[ADR-020 Find similar channels through their videos]] |
| OAuth with PKCE, tokens only in the OS keyring | No client secret in the app, no token on disk | [[ADR-007 OAuth with PKCE and keyring]] |
| stdio only | The client starts the server itself; nothing listens on a network port | [[ADR-009 Stdio transport only]] |
| Like dates come from the likes playlist | The only dated data YouTube gives | [[ADR-010 Like dates from the likes playlist]] |
| A playlist is created only after a person confirms, as a private playlist, and writes are never retried | The AI cannot approve its own write, and a timeout cannot make a duplicate | [[ADR-013 Playlist creation needs a person's confirmation]], [[ADR-014 How playlist videos are chosen]] |
| Recommendations come from a taste profile; one set of account caps for all tools | Explainable results at a known quota cost | [[ADR-017 Recommendations from a taste profile]], [[ADR-021 One account-reading cap for all tools]] |
| Engagement is reported as `all_data` and `period` parts | Each number says what it covers | [[ADR-018 Engagement analysis sources and periods]] |
| Clips under 3 minutes are left out by default | Proposals were full of Shorts | [[ADR-019 Leave out short clips by default]] |
| The notes are checked by a script in CI | The brain stays consistent | [[ADR-012 Brain checks in a standard library script]] |

## 4. Class diagram (UML)
The classes that carry the design. The complete diagrams, with every field and method, are in [[Design Classes]].

```mermaid
classDiagram
  class VideoProvider {
    <<interface>>
    +get_videos(ids)
    +search_videos(query, n)
    +get_channels(ids)
    +get_recent_uploads(channel_id)
    +category_names()
    +ensure_budget(units)
  }
  class AccountProvider {
    <<interface>>
    +liked_videos(limit)
    +subscriptions(limit)
    +playlist_video_ids(max)
    +ensure_write_access()
    +create_playlist(title, description)
    +add_video(playlist_id, video_id)
  }
  class YouTubeProvider
  class CachingProvider
  class FixtureProvider
  class YouTubeAccount
  class QuotaTracker {
    +ensure_budget(units)
    +record(method)
    +remaining
  }
  class Database {
    +get_videos()
    +put_videos()
    +get_spent(day)
    +add_spent(day, units)
    +put_proposal()
  }
  class ProposalStore {
    +save()
    +confirm()
    +claim()
    +finish()
    +decline()
  }
  class AuthService {
    +login(scopes)
    +get_access_token(scope)
    +logout()
  }
  class TokenStore {
    +load()
    +save()
    +delete()
  }
  VideoProvider <|.. YouTubeProvider
  VideoProvider <|.. CachingProvider
  VideoProvider <|.. FixtureProvider
  AccountProvider <|.. YouTubeAccount
  CachingProvider o-- VideoProvider : wraps
  CachingProvider --> Database
  YouTubeProvider --> QuotaTracker
  YouTubeAccount --> QuotaTracker
  QuotaTracker --> Database
  ProposalStore --> Database
  YouTubeAccount ..> AuthService : token
  AuthService --> TokenStore
```

## 5. Sequence diagram (UML): creating a playlist
The most safety-critical flow. More sequences (similar videos, sign-in, recommendations, engagement) are in [[Design Sequences]].

```mermaid
sequenceDiagram
  actor P as Person
  participant AI as AI client
  participant S as Server (tools and services)
  participant DB as Database
  participant Y as YouTube
  AI->>S: propose_playlist(topic, minutes)
  S->>S: validate settings, ensure_budget
  S->>Y: search and video details (cached when fresh)
  S->>DB: save proposal (id, content hash, 15 minute expiry)
  S-->>AI: proposal and hash (nothing created)
  AI->>P: show the plan
  AI->>S: create_playlist(proposal id, hash)
  S->>DB: exists, unused, unexpired, hash matches?
  alt the client can ask
    S->>P: ask: create this private playlist?
    P-->>S: yes (or no, then the proposal is declined)
  else it cannot ask
    S-->>AI: CONFIRMATION_REQUIRED and the terminal command
    P->>DB: python -m ytmcp playlist confirm (in a terminal)
  end
  S->>S: write access and budget (50 + 50 per video)
  S->>DB: claim the proposal (once only)
  S->>Y: create private playlist, add each video (never retried)
  S->>DB: record created, partial or failed
  S-->>AI: playlist URL and any videos that failed
```

## 6. ER diagram
One SQLite file; the links are logical (an ID stored in a column), not SQL foreign keys. Details and retention times: [[Design Data]].

```mermaid
erDiagram
  videos {
    text id PK
    text data
    real fetched_at
  }
  channels {
    text id PK
    text data
    real fetched_at
  }
  searches {
    text query PK
    int max_results PK
    text video_ids
    real fetched_at
  }
  uploads {
    text channel_id PK
    int max_results PK
    text titles
    real fetched_at
  }
  proposals {
    text id PK
    text content_hash
    text title
    text videos
    text constraints
    real expires_at
    text status
    text playlist_id
  }
  quota_usage {
    text day PK
    int units
  }
  searches }o--o{ videos : "lists IDs of"
  uploads }o--|| channels : "recent titles of"
  proposals }o--o{ videos : "holds IDs of"
```

## 7. Cross-cutting design
| Concern | How it is handled | Where |
|---|---|---|
| Quota | One counter shared by every provider; each service checks `ensure_budget(estimate_cost())` before its first call; the count is saved per Pacific day | [[Quota]] |
| Caching | `CachingProvider` wraps a provider: 24 h metadata, 1 h searches, 6 h upload titles | [[Cache]] |
| Errors | `YtmcpError` subclasses with a code and remediation, turned into a result by `tools.py` | [[Errors]] |
| Security | Tokens only in the keyring, never logged; read-only login by default; text from YouTube treated as untrusted | [[Auth]], [[Architecture Overview]] |
| Testing | No network in tests; fakes for HTTP, clock, keyring and browser; 80% coverage gate | [[Testing]] |
| Process | AGENTS.md, a notes-and-skills check in CI, a defect log, traceability | [[Brain]], [[Defect Log]] |

Part of [[Architecture]].
