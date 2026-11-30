# Codebase Guide

The onboarding guide to the code. Read it to learn what each part of the code does, why it is there and how the parts fit together, well enough to explain any file, class or test. It is not a line-by-line walkthrough: for that, read the code next to this page.

Where to go next:
- the one-page summary for the viva: [[Architecture Overview]]
- the diagrams: [[Design Components]], [[Design Classes]], [[Design Sequences]], [[Design Data]]
- what each tool takes and returns: [[Tool Reference]]
- why each decision was made: the ADRs listed in [[Index]]

---

## 1. What the system does

**ytmcp** is a local **MCP server**. An AI client, such as Claude Code, starts it as a child process (`python -m ytmcp.server`) and talks to it over stdin and stdout. The server offers 7 **tools**. The AI calls them, and the server answers using the official **YouTube Data API v3**.

| Tool | Requirement | What it does | Reads or writes | Quota units |
|---|---|---|---|---|
| `find_similar_videos` | FR-1 | Videos similar to a given video | public data | about 102 |
| `describe_video` | FR-1 helper | One video's details | public data | 1 |
| `find_similar_channels` | FR-2 | Channels that publish similar content | public data | 119 |
| `propose_playlist` | FR-5 | Plans a playlist and saves it as a proposal | public data | about 101 |
| `create_playlist` | FR-5 | Creates the proposal as a **private** playlist, only after a person says yes | **writes** to the user's account | 50 + 50 per video |
| `recommend_videos` | FR-3 | Recommendations from the user's likes, subscriptions and playlists | reads the user's account | 137 |
| `analyze_engagement` | FR-4 | Statistics about the user's likes, subscriptions and playlists | reads the user's account | up to 47 |

Public data is read with an **API key**. The user's own data is read and written with their **Google login** (OAuth). YouTube gives each project 10,000 quota units a day, so the server counts every unit and refuses a request **before** it starts if the request would go over the budget.

A second entry point, the **command line** (`python -m ytmcp ...`), lets a person sign in, confirm a playlist, check the quota, start the server and run the local checks.

---

## 2. The shape of the code

### 2.1 Folder map
```
src/ytmcp/            the application
  server.py  cli.py   the two entry points
  config.py           reads settings, builds objects
  tools.py            what the AI client sends in and gets back
  services/           the steps of each feature (one file per feature)
  similarity.py  playlist_planner.py  proposals.py  quota.py
  providers/          all YouTube access (interfaces + implementations)
  auth/               Google sign-in and token storage
  database.py         the one SQLite file
  models.py  errors.py  ids.py  durations.py
tests/                pytest tests, fakes and sample data (no network)
scripts/              brain.py (checks the notes), local_check.py (checks everything)
docs/                 the "brain": notes, ADRs, requirements, this guide
.claude/skills/       Agent Skills (instructions an AI follows for repeat tasks)
.github/workflows/    CI: lint, brain check, tests with the coverage gate
```

### 2.2 The layering rule
**Imports only point down.** A file may import only from layers below it. This one rule keeps the code easy to explain: you can understand any layer without reading the layers above it.

```mermaid
flowchart TD
  entry["1. server.py, cli.py"] --> mid["2. config.py, tools.py"]
  mid --> svc["3. services/*"]
  svc --> logic["4. similarity, playlist_planner, proposals, quota, providers, auth"]
  logic --> db["5. database.py"]
  logic --> base["6. models, errors, ids, durations"]
  db --> base
```

| Layer | Job | Knows about MCP? | Makes network calls? |
|---|---|---|---|
| 1 Entry points | Start things up, register tools, talk to the person | server.py only | no |
| 2 config / tools | Build the objects; check arguments and format results | no | no |
| 3 services | The steps of one feature, in order | no | only through a provider |
| 4 logic and access | Pure scoring and rules; the providers and auth do the HTTP | no | providers and auth only |
| 5 database | All SQL | no | no |
| 6 basics | Plain data, errors, parsing | no | no |

Two rules follow from this:
- **Only `src/ytmcp/server.py` imports the MCP SDK.** Everything below it is plain Python, which is why almost every test can call a function directly without starting a server.
- **Only the providers and `auth` touch the network.** Everything else is either pure logic or goes through a provider interface (SE-6). That is why the tests can swap in fakes.

### 2.3 Life of one request
What happens when the AI calls `find_similar_videos`. Every other tool has the same shape.

```mermaid
sequenceDiagram
  participant AI as AI client
  participant SV as server.py
  participant T as tools.py
  participant S as services/similar_videos.py
  participant P as CachingProvider
  participant Y as YouTubeProvider
  participant Q as QuotaTracker
  AI->>SV: call tool (JSON over stdio)
  SV->>T: similar_videos_tool(provider, ref, top_n)
  T->>T: check arguments
  T->>S: find_similar_videos(...)
  S->>P: ensure_budget(102)
  P->>Q: enough left today? otherwise QuotaExceededError, nothing spent
  S->>P: get_videos([seed]) and search_videos(query)
  P-->>S: from the database if fresh
  P->>Y: otherwise the real API (retries reads, counts units)
  S->>S: rank_similar (similarity.py)
  S-->>T: ScoredVideo list, or a YtmcpError
  T-->>SV: {"results": [...]} or {"error": {code, message, remediation}}
  SV-->>AI: JSON result
```

---

## 3. Ideas you need before reading the code

| Idea | What it means | Where it lives |
|---|---|---|
| **Two provider interfaces** | `VideoProvider` reads public data with the API key. `AccountProvider` does everything as the signed-in user: reading likes, subscriptions and playlists, and creating playlists. Services depend on these interfaces, never on HTTP code | `src/ytmcp/providers/base.py` |
| **Decorator for the cache** | `CachingProvider` *is* a `VideoProvider` that wraps another one. It answers from the database when the data is fresh and asks the real provider otherwise. Services cannot tell the difference | `src/ytmcp/providers/caching.py` |
| **Budget first** | Every service calls `provider.ensure_budget(estimate_cost(...))` before its first API call. Each service has an `estimate_cost` function that adds up the unit costs from `COSTS` | `src/ytmcp/quota.py`, each service |
| **Errors as data** | Every expected failure is a `YtmcpError` subclass with a stable `code` and a `remediation`. The tool layer turns it into `{"error": {code, message, remediation}}`. Stack traces and secrets never reach the AI | `src/ytmcp/errors.py`, `error_response` in `src/ytmcp/tools.py` |
| **Pure core** | Scoring (`similarity.py`) and playlist rules (`playlist_planner.py`) make no API calls and are deterministic: ties are broken by ID, so the same input always gives the same output | those two files |
| **Untrusted text** | Titles and descriptions come from strangers. `clean_text` cuts them to one safe line, and tools that return descriptions add `UNTRUSTED_NOTICE` so the AI does not follow instructions written inside them | `src/ytmcp/playlist_planner.py`, `src/ytmcp/tools.py` |
| **Proposal, then confirm** | A playlist is never created in one step. `propose_playlist` saves a plan with an ID, a content hash and a 15-minute expiry. `create_playlist` only works after a *person* says yes. No argument lets the AI say yes | `src/ytmcp/proposals.py`, `src/ytmcp/services/playlists.py` |
| **Injected dependencies** | Clocks, HTTP functions, the keyring, the browser and `sleep` are passed in as parameters with real defaults. Tests pass fakes, which is how 870+ tests run in seconds with no network | everywhere (look for `fetch=`, `now=`, `clock=`, `backend=`) |

---

## 4. Module guide

Each entry gives the module's **responsibility**, its **main pieces** and anything **worth knowing** about it. The entries go from the bottom layer up.

### 4.1 Basics (layer 6)

**`src/ytmcp/models.py`**: plain frozen dataclasses passed between layers.
- `Video`: id, title, description, channel, tags, category, language, `duration_seconds`, `is_live`.
- `Channel`: id, title, description, keywords, topics, handle, `subscriber_count`. The count is None when the channel hides it.
- `LikedVideo(video_id, liked_at)` and `Subscription(channel_id, title, subscribed_at)`: the user's own data.

**`src/ytmcp/errors.py`**: one class per failure. `YtmcpError` is the base, with `code` and `remediation`. The subclasses group like this:
- Public data: `VideoNotFoundError`, `ChannelNotFoundError`, `ApiKeyMissingError`, `QuotaExceededError`, `YouTubeApiError`.
- Login: `OAuthConfigError`, `AuthRequiredError`, `AuthFailedError`, `WriteAccessRequiredError`, `YouTubeChannelRequiredError`.
- Playlists: `InvalidConstraintsError`, `NoVideosFoundError`, `ProposalNotFoundError`, `ProposalExpiredError`, `ProposalMismatchError`, `ProposalUsedError`, `ConfirmationRequiredError`, `PlaylistWritesDisabledError`.
- Account features: `AccountUnavailableError` (fixture mode has no account), `NotEnoughHistoryError`, `InvalidArgumentError`.
- `InvalidConstraintsError` and `InvalidArgumentError` carry a `fields` dict, so every bad argument is reported at once.
- See [[Errors]].

**`src/ytmcp/ids.py`**: turns user input into IDs.
- `extract_video_id` accepts an ID or a watch, youtu.be, shorts or embed URL.
- `extract_channel_ref` returns `("id", "UC...")` or `("handle", "@name")`.
- Both raise `ValueError` for anything else.

**`src/ytmcp/durations.py`**: `parse_duration` converts YouTube's ISO 8601 durations (`PT1H4M30S`) to seconds.

### 4.2 Storage (layer 5)

**`src/ytmcp/database.py`**: the **only** place with SQL. One SQLite file, `.cache/ytmcp.db` by default.

| Table | Holds | Used by |
|---|---|---|
| `videos`, `channels` | JSON metadata with a `fetched_at` time | the cache (24 h) |
| `searches` | query plus size, and the result IDs | the cache (1 h) |
| `uploads` | a channel's recent upload titles | the cache (6 h) |
| `proposals` | saved playlist plans and their status | proposals |
| `quota_usage` | units spent per Pacific day | quota |

- `Database` has a get and put pair per table, `change_proposal_status` (an atomic "change status only if it is currently X" update) and `prune`.
- `normalize_query` lowercases a query and squeezes its spaces, so "Rust  Lab" and "rust lab" share one cached search.
- Tokens and secrets are **never** stored here (see [[Design Data]]).

### 4.3 Logic and access (layer 4)

**`src/ytmcp/quota.py`**: the daily budget (FR-7.1).
- `COSTS` maps each API method to its unit cost: `search.list` costs 100, inserts cost 50, everything else costs 1.
- The account-reading caps are shared by FR-3 and FR-4: `LIKES_CAP` (500), `SUBSCRIPTIONS_CAP` (200), `PLAYLISTS_CAP` (10) and `PAGE_SIZE` (50) ([[ADR-021 One account-reading cap for all tools]]).
- `QuotaTracker` has `ensure_budget(units)`, which raises before any call, and `record(method)`, which is called after each real call. It also has `spent` and `remaining`.
- The count rolls over at midnight Pacific and is saved in the database, so it survives restarts.
- 10,000 a day minus a 500 reserve.

**`src/ytmcp/similarity.py`**: all scoring. It is pure and deterministic, and is split into four sections:
1. **Videos (FR-1).**
   - `rank_similar(seed, candidates)` scores six signals, each from 0 to 1, with `DEFAULT_WEIGHTS`: text 0.40 (TF-IDF cosine), tags 0.20 (Jaccard), category 0.10, language 0.05, channel 0.10, duration 0.15.
   - It returns `ScoredVideo` objects with a `ScoreBreakdown`, flagged `low_confidence` when tags are missing.
   - Helpers: `tfidf_similarities`, `tag_overlap`, `duration_proximity`.
2. **Topic words.** `top_words(documents, n, exclude)` returns the most common words of 3 or more letters. It skips stop words and format words such as "shorts", counts a word once per document, and breaks ties alphabetically. FR-2 and FR-3 both use it.
3. **Channels (FR-2).**
   - `ChannelProfile` is a channel plus its recent upload titles. `profile_text` leaves the channel **name** out on purpose ([[ADR-020 Find similar channels through their videos]]).
   - `rank_similar_channels` uses text 0.60, keywords 0.25 and topics 0.15. It returns `ScoredChannel` objects.
   - Subscriber counts are never scored.
4. **Taste profile (FR-3).**
   - `build_taste_profile` turns likes and subscriptions into a `TasteProfile`: profile text, top terms, category shares and channel IDs.
   - `rank_for_profile` scores candidates with text 0.60, category 0.20 and channel 0.20.
   - `reason_for` picks one short human reason per result.
   - `LOW_SCORE = 0.25` marks a weak match.

**`src/ytmcp/playlist_planner.py`**: the rules for a playlist (FR-5.1 to 5.3). It is pure.
- `validate_constraints` checks every setting and returns a `Constraints`, or raises `InvalidConstraintsError` listing every bad field. The settings are the topic, total minutes, min and max video minutes, language and title.
  - `min_video_minutes` defaults to 3, so Shorts are left out by default, and 0 turns the minimum off.
- `select_videos` walks the candidates in search order and picks videos until the total is within ±10% of the target. It returns a `Selection`, with notes on what was left out and why.
- `clean_text` makes untrusted text safe to show.

**`src/ytmcp/proposals.py`**: a saved playlist plan (FR-5.4 and 5.5).
- `Proposal` holds an ID, the title, a list of `ProposedVideo`, the constraints, `content_hash`, `expires_at` (15 minutes) and a status.
- `content_hash` is a fingerprint of exactly what would be created. `create_playlist` must be given the same hash, so the plan cannot change between being shown and being created.
- `ProposalStore` wraps the database and moves a proposal through its statuses:

```mermaid
stateDiagram-v2
  [*] --> proposed
  proposed --> confirmed: person confirms in a terminal
  proposed --> declined: person says no
  proposed --> creating: person says yes in the client
  confirmed --> creating: create_playlist
  creating --> created
  creating --> partial: some videos failed
  creating --> failed
```
`claim` (moving to `creating`) is one atomic database update that only works from the expected status, so a proposal can be created **once**, even if two calls race.

**`src/ytmcp/providers/`**: all YouTube access (SE-6).
- `base.py` holds the two interfaces:
  - `VideoProvider`: `get_videos`, `search_videos`, `get_channels`, `get_channel_by_handle`, `get_recent_uploads`, `category_names` and `ensure_budget`.
  - `AccountProvider`: `liked_videos`, `subscriptions`, `playlist_video_ids`, `ensure_write_access`, `ensure_budget`, `create_playlist` and `add_video`.
- `youtube.py` is **all** the HTTP code.
  - `YouTubeProvider` makes the API-key reads. Reads go through `_get_with_retries`: up to 3 retries with waits of 1, 2 and 4 seconds, only on 429, 5xx and rate-limit reasons, with each attempt counted against the quota.
  - `_to_video` and `_to_channel` turn API JSON into models.
  - `YouTubeAccount` does the login-based work. Its reads ask for the read-only scope. Its writes check for the write scope, are **never retried**, and always create **private** playlists.
  - The HTTP functions (`urllib_fetch`, `urllib_post_json`) are parameters, so tests replace them.
- `caching.py` holds `CachingProvider`, the cache decorator described in section 3. It keeps metadata for 24 h, searches for 1 h and upload titles for 6 h, and `ensure_budget` passes through.
- `fixture.py` holds `FixtureProvider`, which answers from the JSON files in `tests/fixtures/`. `YTMCP_PROVIDER=fixture` uses it for demos and the local check. It has no account, so the account tools answer `ACCOUNT_NOT_AVAILABLE`.

**`src/ytmcp/auth/`**: Google sign-in (FR-6). See [[Auth]].
- `pkce.py` makes the PKCE verifier, challenge and state, the proof that the app finishing a login is the one that started it.
- `loopback.py` provides `LoopbackReceiver`, a one-shot HTTP server on `127.0.0.1` that catches Google's redirect.
- `oauth.py` provides `OAuthConfig` (client ID and secret from the environment) and `OAuthClient`, which builds the consent URL, exchanges the code, refreshes and revokes. Error messages contain only Google's short error code.
- `tokens.py` provides `Token` (with `expired`, a 60-second skew) and `TokenStore`, which keeps the token **only** in the OS keyring.
- `service.py` provides `AuthService`, which joins these together:
  - `login(scopes)` opens the browser, waits for the redirect, checks the state with a constant-time compare, exchanges the code and saves the token.
  - `get_access_token(scope)` refreshes when needed and raises `AuthRequiredError` if the scope is missing.
  - `status()` and `logout()`, which revokes and deletes the token.

### 4.4 Services (layer 3)
A service is the **ordered steps of one feature**. Each follows the same pattern: validate the input, call `ensure_budget(estimate_cost())`, read through the provider, compute with the pure layer, and return dataclasses or raise a `YtmcpError`.

| File | Main functions | Steps in one line |
|---|---|---|
| `src/ytmcp/services/similar_videos.py` | `find_similar_videos`, `describe_video`, `build_query`, `estimate_cost` | seed video, then a query from its title and top 3 tags, search 25, `rank_similar` |
| `src/ytmcp/services/similar_channels.py` | `find_similar_channels`, `build_channel_query`, `candidate_channel_ids`, `estimate_cost` | seed channel and its uploads, then a query from upload words (name words left out), a **video** search, the channels behind those videos, their uploads, `rank_similar_channels` |
| `src/ytmcp/services/playlists.py` | `propose_playlist`, `prepare_create`, `create_playlist`, `decline`, `load_open_proposal`, `CreateResult` | propose: validate, search 50, `select_videos`, save the proposal. Create: check it exists, is unused, unexpired and the hash matches, then check write access and budget, claim it, create the private playlist, add each video, record the outcome |
| `src/ytmcp/services/recommendations.py` | `recommend_videos`, `validate_min_video_minutes`, `long_enough`, `confidence_note`, `Recommendations` | read likes, subscriptions and playlist IDs, then build the taste profile, search on its top 3 words, drop known, live and short videos, `rank_for_profile`, explain any low confidence |
| `src/ytmcp/services/engagement.py` | `analyze_engagement`, `validate_arguments`, `estimate_cost`, `top_counts`, `monthly_trend`, `duration_buckets`, `period_stats`, `compare_periods` | read the chosen sources, then get video details and category names, then build the `all_data` part (everything read) and the `period` part (likes dated in the period), each with a `covers` sentence, plus the optional comparison and caveats |

Two things worth knowing:
- `create_playlist` takes `user_approved`. That flag is set only by `tools.py` after the *client* asked the person, or the status is already `confirmed` from the terminal. The AI has no way to set it.
- The engagement statistics functions are pure and take `now` as a parameter, so month boundaries are easy to test.

### 4.5 Tool layer and wiring (layer 2)

**`src/ytmcp/tools.py`** is what the AI sees, and it is independent of the MCP SDK. Each feature has a `*_tool` function that:
1. checks the arguments the AI sent, for example `top_n` from 1 to 50
2. calls the service
3. catches `YtmcpError` and returns `error_response(code, message, remediation[, fields])`
4. formats the success result: rounded scores, `M:SS` durations, URLs, and counts only, never the user's liked titles

The functions are `similar_videos_tool`, `describe_video_tool`, `similar_channels_tool`, `propose_playlist_tool`, `create_playlist_tool` (async, because it may ask the person), `recommend_videos_tool` and `analyze_engagement_tool`. There are also helpers such as `format_duration`, `video_url`, `confirmation_message` and `UNTRUSTED_NOTICE`.

**`src/ytmcp/config.py`** is the wiring. It reads `.env` and the environment and builds objects for both entry points, and it imports neither of them.
- `build_provider()` picks the provider: `CachingProvider(YouTubeProvider)` normally, or `FixtureProvider` when `YTMCP_PROVIDER=fixture`.
- `build_services()` returns `Services` (provider, account, store). Reads and writes share **one** `QuotaTracker`.
- `build_auth_service()`, `build_store()`, `build_quota_tracker()` and `default_cache_path()`.
- A missing API key or OAuth setup is not fatal at startup. The tool that needs it reports a clear error instead.

### 4.6 Entry points (layer 1)

**`src/ytmcp/server.py`**
- `create_server(provider, store, account)` registers the 7 tools on the MCP SDK's server. Each tool has a typed signature, a docstring (which becomes the tool description the AI reads) and annotations such as `read_only_hint`.
- `ask_user` uses **elicitation**: the server asks the person directly through the client, with the `ConfirmPlaylist` form. If the client cannot ask, it returns `"unsupported"`, and the tool answers `CONFIRMATION_REQUIRED` with the terminal command to run instead.
- `main()` loads `.env`, calls `build_services()` and runs over stdio.

**`src/ytmcp/cli.py`** (with `src/ytmcp/__main__.py`) handles `python -m ytmcp <command>`:
- `auth login [--write] | status | logout`
- `playlist confirm <id>`: refuses to run without a real terminal, shows the plan, and needs a typed "yes"
- `quota status`: today's count in Pacific time and the time until reset
- `serve`
- `local-check`

Clocks, input and subprocess runners are parameters of `main`, so every command is tested without side effects.

---

## 5. Feature flows at a glance

| Feature | Entry tool | Service | Pure logic used | API calls (cold) |
|---|---|---|---|---|
| FR-1 similar videos | `find_similar_videos` | `similar_videos.py` | `rank_similar` | videos, search, videos |
| FR-2 similar channels | `find_similar_channels` | `similar_channels.py` | `top_words`, `rank_similar_channels` | channels, playlistItems, search (videos), videos, channels, playlistItems x15 |
| FR-3 recommendations | `recommend_videos` | `recommendations.py` | `build_taste_profile`, `rank_for_profile` | likes pages, subscriptions, playlists, videos, search, videos |
| FR-4 engagement | `analyze_engagement` | `engagement.py` | its own pure stats functions | likes, subscriptions, playlists, videos, videoCategories |
| FR-5 playlists | `propose_playlist`, then `create_playlist` | `playlists.py` | `validate_constraints`, `select_videos`, `content_hash` | search, videos, then playlists.insert and playlistItems.insert |
| FR-6 sign-in | the `auth` command | `auth/service.py` | none | Google OAuth endpoints |
| FR-7 quota and cache | every tool | every service | none | none (it limits them) |

The detailed sequence diagrams are in [[Design Sequences]]. The per-feature notes are [[Similarity]], [[Channels]], [[Recommendations]], [[Engagement]], [[Playlist]], [[Auth]], [[Quota]] and [[Cache]].

---

## 6. Tests

### 6.1 Strategy
- **No network, ever** (TQ-5). Every test uses fakes or sample data, so the suite runs in about 5 seconds and costs no quota.
- **The coverage gate is 80%.** It is enforced by `pytest --cov-fail-under=80` in CI and in the local check. Coverage is about 98% today.
- **Test the layer, not the wiring.** Most tests call a pure function or a service directly with a fake provider. A smaller set starts the real MCP server in memory and calls tools over the real protocol, to prove registration, argument schemas and elicitation.
- **Every defect gets a regression test.** The test name is in the [[Defect Log]] row.

### 6.2 Fakes and sample data
| File | Stands in for |
|---|---|
| `tests/conftest.py` | Shared fixtures: `provider` (a `FixtureProvider` on the sample files) and an autouse fixture that closes every `Database` a test opens |
| `tests/fake_youtube.py` | `FakeYouTube`, a fake HTTP `fetch` for `YouTubeProvider`. It answers from `tests/fixtures/youtube/*.json`, records every call and can queue errors |
| `tests/fake_playlists.py` | `FakeAccount`, an in-memory `AccountProvider` that records reads and writes and can be told to fail |
| `tests/fake_auth.py` | An in-memory keyring and a pretend Google for the login tests |
| `tests/fixtures/` | Sample videos, channels, uploads and categories, plus raw API responses under `youtube/` |

### 6.3 Test file map
| Area | Files | What they prove |
|---|---|---|
| Basics | `tests/test_ids.py`, `tests/test_durations.py` | URL and ID parsing; ISO durations |
| Storage | `tests/test_database.py` | Every table's get and put, expiry, atomic status changes, prune |
| Quota | `tests/test_quota.py` | Costs, the reserve, the Pacific-day rollover, saving across restarts |
| Scoring | `tests/test_similarity.py`, `tests/test_channel_similarity.py` | Each signal, the weights summing to 1, deterministic ties, names not scored |
| Providers | `tests/test_youtube_provider.py`, `tests/test_caching_provider.py`, `tests/test_fixture_provider.py`, `tests/test_youtube_account.py` | Reads, retries and their limits, quota per call, the cache's hits, misses and expiry, the account's paging, scopes and the no-retry rule for writes |
| Sign-in | `tests/test_pkce.py`, `tests/test_loopback.py`, `tests/test_oauth.py`, `tests/test_tokens.py`, `tests/test_auth_service.py` | PKCE values, the redirect receiver, the token exchange and refresh, keyring-only storage, scope checks, no secrets in errors |
| FR-1 | `tests/test_similar_videos.py`, `tests/test_similar_videos_tool.py`, `tests/test_describe_video.py` | The query, ranking, quota first, output shape, error codes |
| FR-2 | `tests/test_similar_channels.py`, `tests/test_similar_channels_tool.py` | The query from uploads, candidates from a video search, cost, output shape |
| FR-3 | `tests/test_recommendations.py` | Taste profile, reasons, exclusions, minimum length, confidence, the caps, the tool and the protocol |
| FR-4 | `tests/test_engagement.py` | Argument checks, stats, month boundaries, the `all_data` and `period` parts, caveats, the tool and the protocol |
| FR-5 | `tests/test_playlist_planner.py`, `tests/test_proposals.py`, `tests/test_playlist_service.py`, `tests/test_playlist_tools.py`, `tests/test_playlist_server.py` | Validation, selection within ±10%, the hash and expiry, create once only, a person must confirm, private only, elicitation over the real protocol |
| Entry points | `tests/test_server.py`, `tests/test_cli.py`, `tests/test_cli_commands.py` | The tool list and annotations; `auth` and `playlist confirm` (refuses without a terminal); `quota status`, `serve`, `local-check` |
| Brain | `tests/test_brain.py` | The note checker, search and note creation |

---

## 7. Tooling around the code

| Thing | What it is | Run it |
|---|---|---|
| `scripts/local_check.py` | Builds, lints, checks the notes, runs the tests with the coverage gate, starts the server and calls the read-only tools (SK-2) | `python scripts/local_check.py` |
| `scripts/brain.py` | Checks the notes (links, Index, ADR format, no unfinished markers, every code path named in a note exists), searches them, creates new notes | `python scripts/brain.py check` |
| CI (`.github/workflows/ci.yml`) | On every push and pull request: install, `ruff check .`, the brain check, and pytest with the 80% gate | automatic |
| Skills (`.claude/skills/`) | Instructions an AI assistant follows: `video-to-playlist` (SK-1), `local-check` (SK-2), and `brain-query`, `brain-ingest`, `brain-refine` (SK-3). Each has an `evals.md` | ask the assistant; results are in [[Skill Evaluations]] |
| The brain (`docs/`) | The project's notes as an Obsidian vault: Areas (how each part works), ADRs (decisions), Projects (plans, defect log), Resources (requirements, traceability, guides) | open `docs/` in Obsidian, or start at [[Index]] |

---

## 8. Making common changes

**Add a new read-only tool**
1. Write the steps in a new `services/` file, calling `ensure_budget(estimate_cost())` first.
2. Add a `*_tool` function in `tools.py` that checks the arguments, catches `YtmcpError` and formats the result.
3. Register it in `create_server` in `server.py`, with a clear docstring and `read_only_hint=True`.
4. Add it to `EXPECTED_TOOLS` in `scripts/local_check.py` and to the tool-list test in `tests/test_server.py`.
5. Write the tests, update [[Tool Reference]], add a [[Traceability]] row and a [[Log]] line.

**Call a new YouTube API method**
1. Add its unit cost to `COSTS` in `quota.py`.
2. Add a method to the right interface in `providers/base.py`, then implement it in `youtube.py`, `caching.py` (if it can be cached) and `fixture.py`.
3. Add a sample response under `tests/fixtures/youtube/` so `FakeYouTube` can serve it.

**Change a scoring weight or threshold**
- Change only `similarity.py`. The weights must still sum to 1, and a test checks that.
- Record why in an ADR, because the weights are TBD-2.

**Add an error**
- Add a subclass of `YtmcpError` in `errors.py` with a `code` and a `remediation`.
- Raise it in the service. The tool layer reports it without further changes.

**Never** (see AGENTS.md):
- add a way for the AI to confirm a write
- retry a write
- edit or delete on YouTube
- store a token anywhere but the keyring
- make a live API call in a test

---

## 9. Questions you will be asked

- **Why two provider interfaces?** Public data and the user's own data need different credentials (an API key, or a login) and different rules: writes are never retried and need write permission. Keeping them apart means a public-data feature cannot accidentally touch the account. See [[Providers]].
- **How does the AI never create a playlist without permission?** There is no argument for approval. The server asks the person through the client (elicitation), or the person types "yes" in a terminal. The content hash stops the plan changing in between. See [[ADR-013 Playlist creation needs a person's confirmation]].
- **Why check the quota before calling?** A request half done when the quota runs out wastes units and leaves a confusing result. `estimate_cost` is an upper bound, so the check is conservative. See [[Quota]].
- **Why TF-IDF and not an AI model?** It is explainable (every score has a breakdown), deterministic, free and fast enough, and the metadata-only rule rules out transcripts. See [[ADR-002 Metadata similarity]] and [[ADR-011 Metadata only, no transcripts]].
- **Why search videos to find channels?** A channel search matches channel names. A video search matches content, and its channels are the candidates. See [[ADR-020 Find similar channels through their videos]].
- **How are tests fast and offline?** Every outside thing (HTTP, clock, keyring, browser, terminal) is a parameter, and tests pass fakes.
- **Where is the user's data stored?** Cached public metadata, the quota count and proposals are in the SQLite file. Tokens are only in the OS keyring. Likes and subscriptions are never stored. See [[Design Data]].

Part of [[Architecture]].
