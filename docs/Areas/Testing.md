# Testing

How we check the project works.

## Tests
- `pytest` runs unit and tool tests in `tests/`.
- Tests use fixtures only (`tests/fixtures/*.json` via `FixtureProvider`), no live API calls (TQ-5). See [[Providers]].
- Coverage must be at least 80% (SRS 5.4). CI fails below that (`--cov-fail-under=80`).

## CI (`.github/workflows/ci.yml`)
Runs on every PR to `main`: ruff lint, pytest with the coverage gate, gitleaks secret scan.

## local-check skill (SK-2)
- Skill: `.claude/skills/local-check/SKILL.md`
- Script: `python scripts/local_check.py` (or `python -m ytmcp local-check`, which runs it)
- Steps, each reported PASS/FAIL:
  1. build - the `ytmcp` package imports
  2. lint - `ruff check .`
  3. brain - `python scripts/brain.py check` validates the notes and skills (see [[Brain]])
  4. tests - pytest with the 80% coverage gate
  5. server - starts `python -m ytmcp.server` over stdio and calls `find_similar_videos`, `describe_video`, `find_similar_channels` and `propose_playlist` on fixture data (never `create_playlist`, and with a throwaway database), and checks that `recommend_videos` and `analyze_engagement` are registered (they are not called: they need a real account)
- Exits with code 1 if any step fails.

Part of [[Architecture]].

## Test plan (TQ-1 to TQ-6)
Every test uses fixtures, a fake HTTP layer or a fake keyring, never the live API (TQ-5). The suite is run with `pytest` and has 874 tests. The groups below are by purpose; the file names say where each lives.

| Kind | What it proves | Main files in `tests/` |
|---|---|---|
| Unit | One function or class on its own: ID parsing, durations, PKCE, scoring, the database, tokens, the planner, the quota counter | `test_ids.py`, `test_durations.py`, `test_pkce.py`, `test_similarity.py`, `test_database.py`, `test_tokens.py`, `test_playlist_planner.py`, `test_proposals.py`, `test_quota.py` |
| Integration | Parts working together: a service with a provider, the cache over a provider, the YouTube provider over a fake HTTP server, sign-in over a fake Google | `test_similar_videos.py`, `test_similar_channels.py`, `test_channel_similarity.py`, `test_recommendations.py`, `test_engagement.py`, `test_caching_provider.py`, `test_youtube_provider.py`, `test_youtube_account.py`, `test_auth_service.py`, `test_oauth.py`, `test_loopback.py`, `test_playlist_service.py`, `test_fixture_provider.py` |
| System (FR-1 to FR-5) | The tools called the way an AI client calls them, through the MCP server and a real MCP client session | `test_server.py`, `test_similar_videos_tool.py`, `test_describe_video.py`, `test_similar_channels_tool.py`, `test_playlist_tools.py`, `test_playlist_server.py`, `test_cli.py`, `test_cli_commands.py`, and the server step of `scripts/local_check.py` over stdio |
| Negative | Bad input and bad state are refused cleanly, with the error shape from [[Errors]] and no API call | bad video and channel references (`test_ids.py`, `test_describe_video.py`), invalid playlist and recommendation arguments (`test_playlist_tools.py`, `test_recommendations.py`), expired, used or made-up proposals (`test_proposals.py`, `test_playlist_server.py`), no token or a rejected token (`test_youtube_account.py`), no keyring (`test_tokens.py`) |
| Security | Secrets and writes are protected (SRS 5.2 and 5.3) | tokens never in errors or output (`test_youtube_account.py`, `test_cli.py`), `repr` hides secrets and tokens are never written to disk (`test_tokens.py`), the AI cannot confirm and cannot replay a proposal (`test_playlist_server.py`), there is no edit or delete tool (`test_playlist_server.py`), playlists are private and writes are never retried (`test_youtube_account.py`), the confirm command refuses without a real terminal (`test_cli.py`) |
| Brain and skills | The vault and skill checker (SK-4) | `test_brain.py` (112 tests) |

## Test cases by feature
| Feature | Example cases (all in `tests/`) |
|---|---|
| FR-1 similar videos | a link, a short link and a bare ID all work; the seed is left out; results are ranked; a missing video gives an error with a fix |
| FR-2 similar channels | an ID, an @handle and a URL work; candidates come from a video search; a similar name does not beat similar content; hidden subscriber counts are handled |
| FR-3 recommendations | liked, saved, live and short videos are left out; weak scores are flagged; fewer than 5 likes is flagged; the likes cap is the same as FR-4 |
| FR-4 engagement | the period part and the all-data part are separate; a like outside the period counts only in all-data; compare mode; no likes gives a caveat |
| FR-5 playlists | arguments checked before any call; the total is within 10% of the target; no duplicates; the proposal expires after 15 minutes; only a person confirms; a partial failure is reported and not retried |
| FR-6 sign-in | PKCE; read-only scope by default; write scope only at the first creation; refresh and re-sign-in; tokens only in the keyring |
| FR-7 quota and cache | the budget is checked before a call; the count survives a restart; cached data expires after its time (24 h, 1 h, 6 h) |

## Execution results
Run on 2026-12-02 on the `docs/codebase-guide` branch (same code as `main`):

| Check | Result |
|---|---|
| `pytest` | 874 passed, 0 failed |
| Coverage | 98% of 2057 statements (the gate is 80%); every module is above 85% except `__main__.py`, a two-line entry point |
| `ruff check .` | no problems |
| `python scripts/brain.py check` | passes (the notes and 5 skills) |
| `python scripts/local_check.py` | PASS on build, lint, brain, tests and server |
| CI (`.github/workflows/ci.yml`) | runs install, ruff, the brain check and pytest with the gate on every pull request to `main` and every push to `main` |

Real runs with a real key and a real account are not part of the suite. A person did them by hand and wrote the results in [[Stage 3 Review]] and [[Skill Evaluations]]; the defects they found are in [[Defect Log]], each with a regression test.

## Skill evaluation results
Every skill has an `evals.md` next to its `SKILL.md`, and a person judged the results (TQ-7). The full table is in [[Skill Evaluations]].

| Skill | Cases | Result |
|---|---|---|
| `brain-query` | 5 | Pass (Stage 3, 2026-11-26) |
| `brain-ingest` | 5 | Pass |
| `brain-refine` | 5 | Pass |
| `local-check` | 4 | Pass |
| `video-to-playlist` | 5 | Cases 2 and 3 pass with a real account; case 4 run on fixtures; case 5 run by the assistant; case 1 not run because it needs a client that asks the user a question |

## Defects and regression tests (TQ-8)
Fifteen defects (D-1 to D-15) are in [[Defect Log]]. Each row names how it was found, the fix and the test that stops it coming back. A new defect gets a row and a regression test before its fix is merged.
