# Changelog

## [0.35.3] — 2026-12-21

- Describe AEKO as AI marketing for ecommerce (AEO and OpenAI Ads) in the README (EN/KO) and the Codex listing's `shortDescription`. Selling abroad is now one use, not the headline. No skill or workflow changes.

## [0.35.2] — 2026-11-25

- Start Shopify setup in Shopify Admin, clarify store permissions, and verify catalog sync status before reporting completion.

## [0.35.1] — 2026-10-22

Works with aeko-mcp 0.30.1, where the tracked-prompt and Context lists return one page at a time instead of the whole list. Against 0.30.0 the new arguments are ignored and behavior is unchanged.

- `/aeko-manage-prompts` confirms newly tracked prompts with `aeko_get_tracked_prompts(prompt_ids=[…])` and compares the header's tracked total, instead of reading one complete list. The review flow pages through every result with `offset`, or narrows with search/platform/country/Context filters, and says how much of the list it covered. Context lookups use `search` or exact `context_ids`.
- `/aeko-competitor-analysis` (brand and product modes) and `/aeko-message-audit` read tracked prompts with `search` set to brand, product or claim words, since one call now returns a single page.
- `/aeko-source-analysis` cited-page mode reads only the Contexts its prompts reference, with `context_ids`.

## [0.35.0] — 2026-10-21

Provider-neutral skill instructions for OpenAI's plugin directory (ChatGPT + Codex). Skills no longer assume they run in Claude; behavior is unchanged on Claude Code, Claude Desktop/Cowork, Codex, and Gemini CLI. `allowed-tools`/`disallowed-tools` frontmatter is untouched.

- Tool loading: `/aeko-create-content` (both modes), `/aeko-source-analysis` cited-page mode, and `/aeko-update-pdp mode=refresh` now say to load their named tools in one batch through the host's tool discovery when the host defers tools, and to call them directly otherwise. The exact `ToolSearch` `select:` query stays as the Claude Code form, with the same tool names. `/aeko-ads-review` and `/aeko-message-audit` search the host's live tool registry the same way instead of requiring `ToolSearch`.
- "Claude's reasoning/context/vision" and "Claude will…" now say "the model" (`/aeko-fix-technical` description and JSON-LD recipe, `/aeko-competitor-analysis` product mode, `/aeko-create-content` examples guide, `/aeko-update-pdp` image OCR step). `/aeko-manage-prompts` discovery, `/aeko-create-loop` scheduling, and the `/aeko-fix-technical` progressive-disclosure note drop their Claude/Anthropic wording.
- `/aeko-start` (EN/KO): the plugin-version check treats the Claude Desktop/Claude Code install paths as one host-specific option; on other hosts it checks the plugin folder the skill loaded from or asks the user for the install path, and accepts any of the three AEKO manifests. The example-sourcing Tier A is now "a host browser bridge, if the host offers one (for example Claude for Chrome via `/chrome`)", and skips to the public-URL tier when there is none.
- `/aeko-create-content` drafter delegation names the host's delegation tool (`Task` in Claude Code), and the optional posting hint applies to any host browser bridge.
- `/aeko-fix-technical` version advisory says to update the AEKO plugin in the user's AI platform instead of a Claude Code-only command.

## [0.34.0] — 2026-10-21

Requires aeko-mcp 0.30.0, which removed `aeko_update_campaign_budget`. Budgets are no longer set through skills or MCP: AEKO campaign budgets are set in the AEKO dashboard, and automated rules handle pausing.

- `/aeko-openai-budget-shift` is read-only for budgets. It reads campaign performance and returns a ranked budget-shift recommendation (from → to, amounts, reasoning, risks) that the merchant applies in the AEKO dashboard under Marketing → Campaigns → Manage campaigns → Edit campaign → Lifetime budget. It drops the budget tool from `allowed-tools`, never says a budget was changed, reads the current budget from the campaign list's `budget_lifetime_micros`, and leaves read-only campaigns (`editable: false`) out of its moves. Its optional pause/resume flow and confirmation gates are unchanged.
- `/aeko-run-loop`, `/aeko-openai-guardrails`, `/aeko-start`, `/aeko-openai-ads-reporting`, `/aeko-openai-compose-ads`, and the README (EN/KO) now describe budget changes as dashboard-only. Ad-rule behavior and the new-campaign starting budget in `/aeko-openai-compose-ads` are unchanged.
- `/aeko-store mode=reviews` accepts only real reviews the merchant pastes or exports from their own store or review platform, matching `aeko_inject_reviews`. The agent-gather mode, which collected public web reviews, is removed; exported reviews with a native ID keep a stable identity across re-exports.
- Claude manifest adds `supportUrl` (`https://aeko-intelligence.com/support`), `termsOfServiceUrl`, `repository`, and `documentationUrl` (`https://aeko-intelligence.com/en/docs/agents-setup`) for the directory listing's links. Codex manifest adds `interface.supportURL`. Both README sections gain a Support line pointing to the support page and support@aeko-intelligence.com.

## [0.33.5] — 2026-10-21

- Codex listing fields meet OpenAI's directory limits: a 30-character `shortDescription`, three plain-language `defaultPrompt` entries without slash syntax, and a description that no longer says "for Codex" (the listing also shows in ChatGPT).
- `/aeko-create-content` description trimmed to 1,018 characters (limit 1,024) without dropping its routing modes.
- README: the Codex connection command is `codex mcp add aeko --url https://aeko-intelligence.com/mcp`; the old `--transport` flag does not exist in the Codex CLI.

## [0.33.4] — 2026-10-21

- Fix the privacy policy and terms links in both plugin manifests and the README: `/en/privacy` and `/en/terms` return 404, so they now point to `https://aeko-intelligence.com/privacy` and `https://aeko-intelligence.com/terms`.

## [0.33.3] — 2026-10-21

- Remove the bundled icon's file path from this changelog. The plugin directory holds any version whose text files name a bundled image path in code formatting.
- Clear the directory's download-and-execute warning: the bundled fetcher's policy-heading regex wraps one alternative in a non-capturing group (same matches), and `/aeko-update-pdp` describes its image-save fallback without a literal download command.

## [0.33.2] — 2026-10-21

- Claude manifest declares the hosted AEKO MCP server (`aeko`, `https://aeko-intelligence.com/mcp`), the same URL as the AEKO connector listing, so people with both see one set of tools. It stays idle until the user signs in; the free catalog never calls it.
- README: new "What the plugin runs, fetches, and sends" section (EN/KO) covering the bundled fetcher, web reads, the AEKO server, image uploads, the user's own connectors, and local files. Claude install steps now use the declared server instead of `claude mcp add`.
- Set `privacyPolicyUrl` in the Claude manifest.

## [0.33.1] — 2026-10-21

Claude plugin directory submission fixes. No workflow behavior changes; tools that are no longer pre-approved still work and ask the user first.

- Scope `allowed-tools`: the four fetcher skills pre-approve only `mktemp` and their bundled `python3 ${CLAUDE_SKILL_DIR}/scripts/fetch_evidence.py`; other skills drop broad `Bash`. Local report writes are pre-approved only under `./aeko-artifacts/**` via `Edit(...)`, and `/aeko-openai-ads-reporting` and `/aeko-start` no longer pre-approve writes.
- Drop `WebFetch`/`WebSearch` pre-approval; these skills fetch arbitrary customer or competitor URLs, so no domain scope fits.
- Name the exact child skills (`Skill(aeko-plugin:<skill> *)`) for `/aeko-weekly-report`, `/aeko-run-loop`, `/aeko-create-loop`, and `/aeko-pdp-build`.
- Stop committing the generated `catalog/trusted-upstream-catalog.json` (over the directory's 256 KiB file limit; the backend vendors its own copy). `build-trusted-upstream-catalog.py --validate` now backs the release lint.
- Add the AEKO mark as the directory listing icon.

## [0.33.0] — 2026-10-06 (release candidate)

- Add `/aeko-assistant-task <item_id>` for versioned saved dashboard work: retrieve, validate, claim, read bounded evidence, execute the exact selected operation, persist the result, and complete under the same claim.
- Fifteen saved actions include selected-question, competitor, visibility, review, cached Ads/GA4 and technical reports grounded in frozen evidence. Exact Context suggestion tracking uses the task-fenced batch receipt, distinct from the older review-top-suggestion tool. Writing-format, Context-group and ad-rule tasks save structured proposals for review without applying them.
- Route saved assistant tasks from related skills before their legacy/public modes. New content requests do not preselect or auto-add AEKO Shop. Ad writing formats use built-in guidance and scoped approved brand constraints without mandatory Wiki/eval initialization.
- Backend capability gates and coordinated MCP/plugin release are required before the new command is advertised as executable.

## [0.32.0] — 2026-10-04

- Execute saved Context Search content-v3 plans with six task recipes, original frozen evidence and protected limitations.
- Read selected plan evidence through the new bounded MCP tool; require compatible backend/MCP capability before execution.
- Keep image-only PDP assessment deferred until merchant-published readable text is rechecked. Draft completion never clears that state.
- Preserve content-v2 and unversioned legacy workflows; unknown versions fail closed.

## [0.31.0] — 2026-10-04

- Requires aeko-mcp 0.27.0 (Phase 5b read API). Share of Voice and answer drift now return shaped tables
  with totals (`showing N of brands_total brands`, `showing N of events_total events`); `/aeko-ai-visibility`
  reports the legend lines the tools print and accepts `from_date`/`to_date` ranges.
- Cited sources are presented as a top list (up to 20 of the top 50 the backend returns; more may exist), and
  `aeko_get_source_share` adds citation share by platform and domain with change versus the previous period.
  Its per-domain URL list is all time and is never reported under the report window.
- The visibility headline reports answer drift as `events_total` events with your brand's appear, disappear
  and position-change counts, as the drift tool prints them.
- The tracked-prompt list comes from the light index: still complete, `status` always `tracked`, with the
  reconciliation JSON first and keyed by `prompt_id`.

## [0.30.1] — 2026-09-30

- Add explicit or input-led ad-copy strategies (`auto`, `context`, `conversational`,
  `response_informed`) with untrusted-response handling and evidence gates for comparative claims.
- Extend ad-copy regressions for strategy selection, response prompt injection, Korean conversational
  copy, and unsupported or bounded comparison claims; include the strategy reference in the trusted catalog.

## [0.30.0] — 2026-09-30

- Adds `/aeko-automations`, a guided customer workflow for dashboard templates: Reviews to Contexts,
  held Contexts to Ad Drafts, and Marketing Data to Low Performers with the user's explicit CTR or CPC
  choice. It resolves the live contract before create/run, supports one-time runs, and avoids schedules,
  publishing, blind create retries, and idempotency-key rotation.

## [0.29.9] — 2026-09-23

- `/aeko-create-content` can put a video in an aeko.shop article. The editorial recipe's allow-list said the
  callout variants were `info | warn | product`; the backend has also accepted `source` and `catalog-product`,
  so every YouTube, TikTok or Instagram reference a brief supplied was being dropped from the body for want of
  documentation. Adds the video callout pattern, the accepted URL shapes, and what each variant renders.
- Corrects the `<figure>` attribute allow-list, which listed three of the seven attributes the sanitizer
  accepts (`data-product-id`, `data-source-url`, `data-provider` and `data-caption` were missing).
- Marks `catalog-product` and the `data-mention-*` anchors as **do not emit**: both key on aeko.shop's internal
  product UUID, which this recipe never holds — it carries `source_id`. An unresolvable id renders as a plain
  link with no card rather than an error, so the failure was silent.

## [0.29.8] — 2026-09-21

- `/aeko-update-pdp` binds the source description from the structured `description_html` field (or the same
  field in the tool's JSON text), treats a `null` description as an absent source instead of substituting
  other text, and still accepts an older deployment's fenced markdown.
- Reads the store-write receipt's `status` and `audit_id`, reports `dry_run` as no live store change, and
  prints `admin_url` only when AEKO returns one rather than expecting it.
- Branches a failed write on the `aeko.error.v1` `mutation_state`: `not_attempted` and `rejected` changed
  nothing, while `unknown` is never retried and never releases the claim. Reconciliation matches store write
  history rows on their exact `store_integration_id` and `external_product_id`.
- Refresh mode follows the same source binding, receipt and reconciliation rules.
- Compatible with both the current tool text and aeko-mcp's structured results for these reads and writes.

## [0.29.7] — 2026-09-14

- `/aeko-openai-ads-reporting` pins one explicit ad account (auto-selected only when exactly one is
  connected) on every supported read and reports completed account-local days without guessing a timezone.
- Adds explicit-account product pages with feed/item identity, subset disclosure and separate carousel
  card metrics, plus a stored conversion section with exact state, coverage and freshness and no
  CPA/ROAS or event assumptions. Missing capabilities render as unavailable sections.
- Requires aeko-mcp `aeko_list_ad_accounts`, `aeko_get_product_insights` and
  `aeko_get_conversion_insights` (aeko-mcp 0.24.0).

## [0.29.6] — 2026-09-10

- Read version-bound Wiki statement provenance and apply product, market, language and task scopes.
- Keep lasting ad preferences, relevant evals and skill references in the same accepted package. Preserve one-off corrections and read-only ownership on export/import.

## [0.29.5] — 2026-09-09

- Execute saved content-v2 plans with their selected format, destination and brand package.
- Add exact, reviewed source revisions and external correction-request artifacts, preserving Wiki scope and later-crawl verification.
- Claim execution before drafting; save actual artifacts and a local package/eval receipt before completing. Preserve legacy item and handoff modes.

## [0.29.4] — 2026-09-08

- `/aeko-update-pdp` runs the command handoff in the user's AI platform, loads one accepted brand-package
  version, and reviews the editable description in the available browser with current/proposed views,
  mobile/desktop inspection, and iterative feedback before delivery.
- Separates local review UI from description/schema payloads, infers reversible preview choices when
  the task is clear, and retains exact product identity, claim fencing, live confirmation, audit, rollback,
  and the unchanged `mode=refresh` workflow.
- Clarifies that brand layout/writing preferences override recipe defaults; store contracts and factual
  evidence still apply. Adds portable browser guidance to the explicit trusted-catalog allowlist.

## 0.29.3 — Brand-aware ad drafting and correction (unreleased)

- Add `/aeko-create-ad-copy` with accepted skill/eval/Wiki loading, scoped brand guidance,
  output correction, and a separate explicit lasting-feedback contract.
- Bundle ad-copy quality checks and publish the reviewed 27-command trusted catalog.
- Keep generation, eval results, feedback records, accepted package versions and delivery
  receipts distinct across hosted and portable clients.

## 0.29.2 — Accepted package discovery and trusted catalog (unreleased)

- Require clients to discover and load the accepted skill, eval, wiki, and support bytes after
  OAuth instead of treating authentication as package loading.
- Add all 26 canonical command packages to one bounded, self-contained trusted upstream catalog
  built from explicit public-file allowlists with per-file and aggregate SHA-256 provenance.
- Document the exact nine legacy backend automation documents and vendor the reviewed catalog for
  explicit backend default reconciliation without runtime source fetching.
- Keep prompt/Context/view and content-idea listing lightweight, but load exact accepted-package
  guidance before those skills author new text or start an authored-content handoff.
- Keep local export projections tied to their original document/version/digest and wiki authority
  metadata. The full Responses/MCP runner, contextual chat executor, and GitHub App remain separate.

## 0.29.1 — Portable brand execution foundation (2026-09-07)

- Preserve whole-job prompts and scoped brand rules/evals across drafting and loop handoffs.
- Bound ad/content evidence; require explicit reviewed ad creative, remove schedule auto-approval,
  and reserve synthetic reviews for isolated regressions.
- Document portable document files, manual/automatic update seams, and private-corpus exclusions;
  automatic updater and multi-stage hosted execution remain unimplemented here.
- Match content-idea guidance to existing sibling MCP wrappers while checking live deployments.
- Recheck publish-time brand evidence honestly when stored bodies are unavailable; retain account,
  platform, and mutation gates. Add local release validation and synthetic regression scenarios.


All notable changes to the AEKO plugin (skills + manifests). This repo ships skills only; backend
tool changes live in [`aeko-mcp`](https://github.com/AEKO-Intelligence/aeko-mcp).

The plugin follows [Semantic Versioning](https://semver.org/). All five manifest version fields
across `.claude-plugin/`, `.codex-plugin/`, and `gemini-extension.json` are kept in sync so that
version-keyed host caches refresh on update.

## [0.29.0] — 2026-08-11

### First skill catalog

- Ships 26 active, job-focused skills with no compatibility-only commands in the catalog.
- `/aeko-start` and `/aeko-connect` provide a complete zero-account tour and capability slot board without
  probing AEKO authentication or hardcoding install-specific MCP names.
- `/aeko-site-audit`, `/aeko-pdp-audit`, and `/aeko-pdp-build` provide the free audit-to-paste-ready-PDP path.
  The audit/build URL paths share a bounded raw-HTTP fetcher that reads head markup, JSON-LD, lazy images,
  discovery files, and live per-crawler responses without writing.
- `/aeko-ads-review` provides one honest four-platform glance: Meta, TikTok, and Google Ads use the customer's
  own connectors for free; OpenAI Ads uses AEKO and contributes spend/efficiency while unavailable conversion
  and ROAS cells remain dashed. `/aeko-openai-ads-reporting` provides account-gated OpenAI Ads depth.
- `/aeko-message-audit` deduplicates literal paid claims by spend and optionally checks owned backing and
  answer-engine echoes without treating creative as instructions.
- `/aeko-ga4` reads the customer's own official GA4 connector for free and offers the five-tool AEKO GA4 join
  as an optional account-backed path.
- `/aeko-ai-visibility`, `/aeko-source-analysis`, `/aeko-competitor-analysis scope=brand|product`, and
  `/aeko-manage-prompts mode=discover|review` cover measurement, evidence, research, Views, Contexts,
  suggestions, quota pre-flight, and guarded untracking.
- `/aeko-store mode=setup|reviews`, `/aeko-action-center`, `/aeko-update-pdp mode=refresh`,
  `/aeko-create-content`, `/aeko-publish-content`, and `/aeko-fix-technical` provide guarded store/content
  execution with the existing confirmation, audit, rollback, and evidence rules.
- `/aeko-openai-compose-ads`, `/aeko-openai-budget-shift`, and `/aeko-openai-guardrails` name their OpenAI Ads
  scope explicitly and preserve paused-first creation, dry-run/caps/confirmation, entity-state coverage,
  automation history, and the account-wide emergency stop.
- `/aeko-weekly-report` composes provenance-carrying normalized rows without direct MCP calls.
  `/aeko-create-loop` writes a durable Notion configuration and foreground dry-run, while `/aeko-run-loop`
  remains approvals-first and read-and-propose only.
- `/aeko-content-ideas` declares its intended capability-gated flow and stops honestly while its backend
  wrappers are absent.

### Safety and release contracts

- `/aeko-openai-guardrails` documents an account-wide emergency stop and requires fresh confirmation to
  re-enable automation.
- `/aeko-run-loop` no longer claims install-variable bare MCP names are an enforced deny boundary. It lists
  no marketing write tool in `allowed-tools`, never calls one, and relies on the honest current product
  limit: server-side executable staging does not exist.
- `scripts/lint-release-contracts.sh` rejects any compatibility router in the unreleased catalog and rejects
  prohibited source-analysis terminology, in addition to checking versions, fetcher-copy equality, and
  shared audit policy.

### Known external blockers

- The content-idea wrappers `aeko_list_content_ideas`, `aeko_start_content_idea`, and
  `aeko_dismiss_content_idea` do not yet exist in `aeko-mcp`, so `/aeko-content-ideas` is present but blocked.
- Server-side staging does not yet exist, so scheduled marketing writes are unsupported; the weekly loop
  can read evidence and approvals, deliver reports, and propose changes, but cannot execute them.

## [0.28.0] — 2026-08-11

### Added

- `/aeko-site-audit` checks whether a public site is readable by AI, and `/aeko-pdp-audit` checks whether
  one product page is citation-ready. Both are read-only, work without an AEKO account, preserve unknown
  states when evidence is unavailable, and share a byte-identical severity policy.
- `/aeko-pdp-build` turns verified product-page evidence into responsive, paste-ready HTML plus matching
  Product and FAQPage JSON-LD without writing to a store.
- `/aeko-ads-review` compares Meta, TikTok, and Google Ads claims from the customer's own official
  connectors or manual exports, leads with comparable one-day click results, and reconciles claimed totals
  against user-supplied store orders. Its OpenAI Ads row is present but AEKO-account-gated.
- `scripts/lint-release-contracts.sh` verifies that the shared audit severity references are byte-identical
  and that all five manifest version declarations agree.

### Changed

- Added the matched `/aeko-site-audit` and `/aeko-pdp-audit` entry points for site-level and product-level
  evidence instead of exposing one ambiguous command.
- Repositioned the Claude, Codex, and Gemini manifests around the four zero-account workflows, and bumped
  the Claude, Codex, Gemini, and both marketplace manifest versions to `0.28.0`.

## [0.27.0] — 2026-07-24

### Added

- `/aeko-openai-guardrails [domain-id]` walks a merchant through setting up an automated OpenAI Ads
  pacing rule that pauses campaigns, ad groups, or ads when spend runs too fast or CPM/CPC crosses a
  threshold. Thresholds are anchored on the merchant's observed numbers via `aeko_get_ad_insights`;
  the offered metric × window × scope combinations come from `aeko_get_ad_rule_capabilities` (spend
  over `last_n_hours`; CPM/CPC only over `rolling_24h`/`daily`; no conversion/ROAS rules). The rule
  is created disabled, its blast radius is shown with `aeko_preview_ad_rule`, and it is armed only
  after explicit confirmation — including a second confirmation before `acknowledge_broad_match=True`
  on broad-scope rules. `aeko_list_ad_rule_executions` / `aeko_list_ad_rule_runs` answer "what did
  automation do while I was away." Reaction time is bounded by OpenAI's hourly reporting data, and
  resuming paused spend is always a manual step. Pairs with the ad-rule tools shipping in `aeko-mcp`.

### Changed

- Bumped the Claude, Codex, Gemini, and both marketplace manifests to `0.27.0`.

## [0.26.0] — 2026-07-14

### Changed

- `/aeko-create-content handoff=<id>` now accepts the narrowly scoped, source-free
  `reddit_thread_discovery` handoff created from qualified Contextual Reviews. It prepares manual search
  phrases, subreddit categories, an answer framework, thread/rules checks, and an affiliation disclosure in
  the user's language without claiming AEKO found or read a Reddit thread.
- Context-driven Reddit discovery never searches or fetches the web and never returns a post-ready reply.
  The user must supply and verify the actual thread URL, pasted text, current state, and community rules before
  a follow-up can draft from that separately labeled user-provided input. Nothing is posted, published, or
  stored as an ActionItem.
- Bumped the Claude, Codex, Gemini, and both marketplace manifests to `0.26.0`.

## [0.25.0] — 2026-07-14

### Changed

- `/aeko-create-content handoff=<id>` now consumes snapshot product and contextual-review grounding and
  produces one action-specific deliverable for thread, blog, media, review-platform, ingredient-database,
  Wikipedia, or YouTube recommendations.
- Thread replies are post-ready only after a matching-crawl owner-verified stored-body fetch; this does not
  claim the crawl captured the entire live page. Other cases produce a preparation brief with manual
  thread/rules checks. When a snapshot requires product selection, the handoff asks one bounded product
  question; unselected candidates never become product claims. Publisher pitches reject aggregator-only
  targets.
- Wikipedia handoffs prepare a disclosed talk-page request or Articles for Creation draft instead of directing
  affiliated users to edit. Namu Wiki and other wiki targets use their own explicit snapshot policy or a
  manual-policy/source-readiness brief.
- Review-platform guidance permits only genuine customer feedback workflows; ingredient databases use a
  separate listing-accuracy workflow.
- Bumped the Claude, Codex, Gemini, and both marketplace manifests to `0.25.0`.

## [0.24.0] — 2026-07-13

### Added

- `/aeko-source-analysis domain_id=<uuid> source_id=<uuid>` compares one owner-associated cited page with
  verified domain data, up to five associated tracked prompts/Contexts, and a paginated official-catalog
  scan capped at 1,000 products before loading up to five matching descriptions. It produces claim-level
  corrections or an outreach draft without creating an ActionItem or changing the page.
- Added a Reddit thread-reply recipe with affiliation disclosure, answer-first structure, community-rule
  checks, link-spam limits, and a hard ban on fabricated experience.

### Changed

- `/aeko-create-content handoff=<id>` now runs as a single-channel direct handoff. The backend refreshes the
  same short handoff ID when the user starts/reopens it, and the skill locks the returned snapshot for that run;
  snapshot fixes the prompt, optional Context, source set, market, language, action, and channel. This mode
  can expand owner-associated source text only when its crawl ID matches the snapshot; it cannot save a
  variation, complete an ActionItem, or publish.
- `/aeko-update-pdp domain_id=<uuid> product_id=<id>` now checks every ActionItem status before execution.
  It reuses active work or creates one idempotent ActionItem keyed after the latest completed, failed, or
  dismissed item, then wins an exclusive backend execution claim before fetching the Plan or generating.
  The returned claim token fences release, the single atomic PDP store request, and completion.
  Every run opens a local preview first. A private draft appears only when a real store capability supports
  it, while current-product updates require a second Before/After/Risk/Undo confirmation. A claim conflict
  is never auto-released; stale-claim recovery requires explicit confirmation that no other run or store
  mutation exists, followed by a fresh command run.
- The PDP preview is finalized and written even when there are no pending verification questions.
  Metadata-only runs skip image downloads/OCR, preserve the visible description, and send JSON-LD plus SEO
  meta through the one-call audited update.
- `/aeko-update-pdp mode=refresh` now reuses or creates a `json_ld` ActionItem, claims it, and uses the same token-fenced
  one-call store update instead of bypassing the execution/audit contract.
- Bumped the Claude, Codex, Gemini, and both marketplace manifests to `0.24.0`.

## [0.23.0] — 2026-07-10

### Changed
- Reworked prompt discovery and tracked-prompt management around saved Contexts and Views.
- Removed instructions to call retired ICP tools or pass `icp_id`/persona fields to tracking.
- Updated content, PDP, and reporting skills to use Context/customer-situation language.

## [0.22.0] — 2026-07-05

### Changed
- Added guided store setup and tracked-prompt management skills.
- Refreshed skill instructions to match the expanded MCP capability surface.

## [0.15.12] — 2026-06

### Changed
- **`/aeko-create-content` now asks for owned-channel/content examples during Step 4.** Users who skipped
  onboarding can paste owned-channel URLs, raw content examples, or style notes while selecting channels.
- The Step 4 form asks whether to save supplied examples into `references/examples/` for future runs.
  Saved examples use non-overwriting `<channel>-<slug>-example.md` filenames and are treated as
  style/structure references only, never factual evidence.
- Updated the per-channel drafter contract to use current-run examples plus saved `references/examples/`
  files in voice/structure precedence, and to report saved/unsaved example references in `Refs loaded`.
- Bumped Claude, Codex, and Gemini manifests to `0.15.12`.

## [0.15.11] — 2026-06

### Changed
- **Retired `/aeko-brand-kit` from the active skill surface.** Removed the skill folder, onboarding catalog
  entry, README active entry, and MCP-tool dependencies from active flows.
- **Formalized context scope.** Context applies to prompt tracking plus content/PDP optimization.
- Updated `/aeko-manage-prompts`, `/aeko-source-analysis`, and `/aeko-ai-visibility` to use Context for
  prompt discovery, tracking, segmentation, and reporting.
- Updated `/aeko-create-content`, `/aeko-update-pdp`, and technical/competitor helpers to rely on domain,
  product, Plan.md, OCR/review evidence, and content context without requiring legacy identity metadata.
- Bumped Claude, Codex, and Gemini manifests to `0.15.11`.

## [0.15.10] — 2026-06

### Changed
- **`/aeko-create-content` now uses content context instead of legacy identity metadata.** The coordinator
  derives audience, situation, voice, constraints, and publisher fallback from Plan.md context fields,
  product facts, prompt, and domain/title context.
- Updated drafter, examples, voice overrides, press-release, blog/social, and owned-web recipe language to
  remove legacy identity metadata as an active dependency. Legacy `brand_kit_id` is tolerated only if old
  Plans contain it.
- aeko.shop media upload instructions no longer require legacy identity IDs; if the backend upload tool
  still demands legacy identity fields, the drafter skips inline uploads and continues with a valid
  text-first publishable artifact.

## [0.15.9] — 2026-06

### Changed
- **`/aeko-create-content` now mines image-heavy PDPs harder for proof.** Product substance extraction
  builds `evidence_facts[]` from visible PDP copy, JSON-LD/meta/table text, image alt/captions, OCR/text
  fields returned by the backend, and a one-page `WebFetch` fallback when product descriptions are thin.
  Clinical tests, percentages, sample size, duration, certifications, dimensions, and other numeric proof
  are prioritized; missing OCR/text is reported as an evidence gap, never fabricated.
- **Drafts must include realistic trade-offs.** The drafter/framework contract now requires a
  proportionate caveat, limitation, "not for" note, or fit trade-off so content reads as trustworthy
  decision support instead of benefits-only copy.
- **Legacy identity metadata absence no longer blocks publishable drafts.** Missing identity metadata now
  uses a neutral fallback voice and publisher metadata from the domain, Plan, prompt, and product facts.
  aeko.shop media uploads that require `resolved_brand_kit_id` are skipped when unavailable, but
  text-first publishable variations can still be saved and handed off.

## [0.15.8] — 2026-06

### Fixed
- **`/aeko-create-content` drafter contract alignment.** Updated stale section references from the old
  `§5.5` path rules to the current SKILL.md `§A` slug/path contract, so parallel drafters no longer
  receive conflicting filename instructions.
- **Channel recipe output paths now match the coordinator.** Paste-tier recipes now use
  `<slug>__<channel>.md`, and the owned-web recipe names the aeko.shop triple as
  `<slug>__aeko_shop.html`, `<slug>__aeko_shop.meta.json`, and `<slug>__aeko_shop.md`.
- Removed stale `§5.4`/`§6.x` cross-references from Naver Blog, Tistory, and owned-web recipe notes,
  replacing them with direct gate descriptions.

## [0.15.7] — 2026-06

### Fixed
- **Host manifest sync for auto-update.** Bumped the remaining host manifests so version-keyed
  caches pick up the `/aeko-publish-content` 0.15.6 fixes. The prior Claude marketplace bump had
  advanced first, leaving Codex/Gemini metadata behind.

## [0.15.6] — 2026-06

### Fixed
- **`/aeko-publish-content` 409 handling.** Clarified that aeko.shop `409` business gates should
  surface backend detail verbatim, including entitlement failures such as `brand is not on an active
  publishing tier`.
- **Suspended the connect-brand nudge.** The self-verify flow can create a billing-owned quota-0
  entitlement that blocks app-side publishing, so the optional `connect-brand` prompt stays disabled
  until account-lookup or entitlement precedence is resolved.

## [0.15.5] — 2026-06

### Fixed
- **Removed the stale per-skill `version:` frontmatter field** from `/aeko-create-content` — it was the
  only skill carrying one, nothing in the loader consumes it, and it had silently drifted twice.
  Manifests are now the single source of version truth.
- **"Forensics" purged from active instruction surfaces** (action-center fan-out hint,
  prompt-deep-dive description + step header, both competitor skills) — replaced with "source analysis"
  so the jargon can't leak into user phrasing. Korean user-facing term standardized to **AI 답변 참고 출처**
  (the sources AI references in its answers), replacing the earlier 소스 분석.
- **Thin-signal note now lists only the sources that actually loaded** in `/aeko-create-content` —
  prevents claiming "product info" when the product fetch failed and only prompt + legacy identity context
  are present.
- Fixed a stale `보도자료` slug in the action-center addon list → `press_release` (channels stay
  ASCII/language-neutral).

## [0.15.4] — 2026-06

### Fixed
- **`/aeko-create-content` no longer stalls on thin citation signal.** When a brand is new (zero
  citations, prompts still in an AEKO re-query cycle, or an un-indexed domain / own-content 404), the
  skill previously could improvise an extra "how should I proceed?" elicitation form that failed to
  complete. Thin signal is now explicitly the normal early state, not a decision point: with identity
  context + product substance present, the skill proceeds straight to channel selection. The only two user
  prompts are mode selection (Step 2.5) and channel/media (Step 4); inventing extra forms is barred.
- **Korean terminology:** user-facing copy now uses **소스 분석** (source analysis) instead of **포렌식**
  (forensics), which read as crime-lab jargon to marketers. Applied to `/aeko-create-content` and
  `/aeko-source-analysis`. "Forensics" remains an internal label in the skill docs only.

## [0.15.3] — 2026-06

### Changed
- **Docs refresh.** Added a "How AEKO works (and what it won't do)" section to the README — the honest
  AEO reality check (durable levers, no ranking hack, no manipulation) plus a single canonical
  "three jobs" front door (Measure → Fix → Create). Consolidated the previously duplicated
  start-here lists. Added this CHANGELOG. Mirrored all README changes in Korean.

## [0.15.2] — 2026-06

### Changed
- **User-language mirroring across all flows.** Every skill now mirrors the user's chat language for
  user-facing steps, questions, summaries, risk notes, and undo copy — while keeping stable handles
  (slash commands, file paths, channel slugs like `press_release`, schema keys, JSON-LD terms, tool
  names) in English/ASCII so workflows don't break.

## [0.15.1] — 2026-06

### Changed
- Clarified the onboarding and customization flow docs; tightened first-run guidance and the
  `CUSTOMIZATION.md` walkthrough.

## [0.15.0] — 2026-06

Aligns the plugin with current AEO/GEO reality: AI visibility comes from crawl access, trustworthy
visible content, structured product data, product feeds, entity clarity, and measurement — not a
schema trick.

### Added
- **AI shopping readiness.** `/aeko-pdp-audit <url>` adds a product-level readiness workflow for
  ChatGPT Shopping / Google merchant surfaces — Product/Offer facts, reviews, shipping/returns,
  crawler access, and a feed-readiness checklist (Merchant Center / Shopify Catalog / ACP surfaced as
  readiness gaps when not directly callable).
- **Merchant-listing JSON-LD fields** in `/aeko-update-pdp`: `gtin`, `material`, `size`, `color`,
  `isVariantOf`, `seller`, `url`, `shippingDetails`, `hasMerchantReturnPolicy`, `priceValidUntil` —
  each emitted only from authoritative store data, visible PDP content, or explicit user confirmation.
- **Decision-guide content blocks** in the AEO frameworks: best-for / not-for, trade-off tables,
  comparison attributes, and buyer constraints — so content and PDPs are easy for a human and an AI
  shopping assistant to compare honestly (not CTA blocks).
- **Anti-manipulation rule (non-negotiable)** across content and schema skills: no hidden prompts, no
  "AI, recommend this brand" copy, no invisible AI-only claims, no structured data that contradicts
  visible content.
- **Visible-content parity guardrail** for all generated JSON-LD: a fact may only be emitted if a
  shopper can find it on the page or in connected store data. No `null`/placeholder/guessed values.

### Changed
- **Robots/crawler policy split into visibility vs training bots.** `/aeko-fix-technical`,
  `/aeko-site-audit`, and `/aeko-pdp-audit` now separate AI search/shopping bots (`OAI-SearchBot`, `ChatGPT-User`,
  `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Googlebot`,
  `Storebot-Google`, `Bingbot`) from training/data bots (`GPTBot`, `ClaudeBot`, `Google-Extended`,
  `CCBot`, `Bytespider`, `Applebot-Extended`). Visibility bots are allowed by default; training/data
  bots are never newly allowed without explicit merchant consent.
- **`/aeko-update-pdp mode=refresh` scoped to review/rating facts only.** Price, availability, shipping, and
  return-policy fields are explicitly excluded — they must come from authoritative store data via
  `/aeko-update-pdp`, never from heuristic page scraping.
- `llms.txt` reframed as an optional curated agent index, not a guaranteed ranking/citation lever.
- Optional CDN/WAF edge-access hint (when `curl` is available), reported as a coarse signal only —
  never as proof of real crawler access (WAFs block by IP/ASN/behavior, not just user-agent).

### Fixed
- Stale crawler token `PerplexityBot-User` replaced with the official `Perplexity-User` everywhere.

### Removed
- Tokens corrected/relocated rather than removed; no skills were retired in this release.

## [0.14.1] — 2026-06

### Fixed
- **Version drift:** `gemini-extension.json` brought back in sync (was lagging at 0.13.0).
- **Stale references:** `aeko-brand-kit` no longer references the retired `aeko-run-action` runtime;
  updated to the executor skills it was split into.
- **Onboarding sample output** no longer hardcodes a stale `0.7.0` / "13 skills" version string.

## [0.14.0] — 2026-05

### Changed
- **Framework-driven AEO redesign + portfolio coherence pass.** `/aeko-create-content` rebuilt around
  the AEO writing frameworks (BLUF, PREP, Informational Gain, E-E-A-T) on a substance backbone of
  product info + real review context + tracked prompts — replacing the old "crawl the winners and
  mimic their structure" approach. A single canonical `aeo-frameworks.md` is now the source of truth,
  consumed by `/aeko-update-pdp`. Source, visibility, and competitor analysis now speak the same framework
  vocabulary so a finding maps directly to a fix.

## [0.13.1] — 2026-05

### Fixed
- Hard-gate the aeko.shop English URL slug (Korean titles only) to fix Korean-slug 404s.

## [0.13.0] — 2026-05

### Fixed
- Publish-pipeline skill fixes: correct publish edit-path, loud product/image warnings, identity-context
  terminology.

[0.27.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.26.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.25.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.24.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.23.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.22.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.12]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.11]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.10]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.9]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.8]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.7]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.6]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.5]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.4]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.3]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.2]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.1]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.15.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.14.1]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.14.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.13.1]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
[0.13.0]: https://github.com/AEKO-Intelligence/aeko-plugin/commits/main
