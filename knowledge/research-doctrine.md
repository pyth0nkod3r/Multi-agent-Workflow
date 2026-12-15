# RESEARCH DOCTRINE — Product & Academic Research Pipeline

**Version:** 1.1 · **Adopted:** 24 Oct 2026 · **Source maps restructured into the six-layer menu:** 15 Dec 2026 · **Status:** canonical cross-project knowledge

Product research is a defined pipeline, not ad-hoc chat work. It is the process that
produces `RESEARCH-*.md` docs in a platform repo. Every research task follows the same
six stages, the same verification discipline, and ends in a committed artifact — never
a chat note. The source map is one menu used for **every kind of research work**, not a
per-subject silo.

> **Tool naming note.** The toolchain below names concrete tools (Firecrawl, Repomix,
> you-search, web_fetch). On any harness, map each to the native equivalent: hosted
> Firecrawl MCP **or** the `firecrawl` CLI; Repomix MCP **or** `npx repomix`; any
> ranked-search provider (You.com / SerpAPI / Jina search) for snippets. The *rules*
> are the doctrine; the tools are interchangeable.

---

## 1. SCOPING

- Define **the question and the decision it serves** (competitive intel, academic
  backing for a feature, feasibility of an API, anti-ban research…).
- **Fix the output home BEFORE starting:**
  - Product research → project repo `docs/RESEARCH-<topic>.md`
  - Cross-project knowledge → `knowledge/<topic>.md` (this repo)
- Never assume a project home — it comes from the task.

## 2. DISPATCH

- Research goes through a **researcher sub-agent dispatch**, never chat-inline.
- Long runs run in the background (background runs survive the orchestrator turn).
- Task text must be **self-contained** (the sub-agent sees none of the chat): goal,
  *verified facts only*, explicit output path, constraints.
- **NO ANCHORING:** never embed own draft conclusions in the task. The researcher
  works independently; merge/override happens afterward, orchestrator holds the final
  decision.
- Model choice matters: task-following models only (loose models leak identity and
  ignore constraints).
- Failure protocol: on death/timeout, **REINJECT the same run** (resume from its
  conversation/disk state) — never a fresh dispatch for the same task. Go inline only
  after SEVEN failures of the same unit (raised from 5, 25 Oct 2026).
- After dispatch: **STOP POLLING.** Wait for the completion/timeout notification; then
  diff-check disk against acceptance criteria.

## 3. SOURCE GATHERING — escalation ladder

Always use the narrowest tool that fits:

| Step | Tool | When |
|---|---|---|
| 1 | Ranked web search (you-search / SerpAPI / Jina search) | No URL yet — snippets first (cheapest) |
| 2 | `firecrawl_scrape` | Have a URL, need full clean content (incl. JS-rendered pages, PDFs) |
| 3 | `web_fetch` / `web_extract` (or plain HTTP GET) | One known static page — cheapest fallback |
| 4 | `firecrawl_map` + scrape | Big site, need the right subpage |
| 5 | `firecrawl_crawl` | Bulk-extract a whole section (e.g. all `/docs/`) |
| 6 | `firecrawl_monitor` | Ongoing change detection → alerts (pricing pages, changelogs) |
| 7 | scrape + `interact` | Clicks, forms, login, pagination, infinite scroll |
| 8 | `firecrawl_agent` | Multi-page structured extraction → JSON (competitor pricing tiers etc.) |

**Specialized indexes:**

- `firecrawl_research_search_papers` — semantic paper index (arXiv, PubMed, bioRxiv,
  medRxiv). **THE paper search.** Supporting tools: `read_paper`, `inspect_paper`,
  `related_papers`.
- `firecrawl_developer_search` — library/API/error questions from issues, merged PRs,
  READMEs, docs.
- `firecrawl_gov_search` — US federal/state/local statutes, regulations, cases.
- **Repomix** (`pack_remote_repository` / `pack_codebase` + `grep_repomix_output`) —
  codebase recon; pack the repo, then grep-first.

**⚠️ GOTCHA:** `categories:["research"]` on generic web search is a **WEBSITE FILTER
ONLY** — never the paper index. Paper searches MUST use the dedicated research index
(or arXiv / PubMed / Semantic Scholar APIs directly).

**LABOR DIVISION:**

| Question type | Tool |
|---|---|
| How does this repo work / where is X code? | Repomix |
| What does this website/product/paper say? | Firecrawl |
| Ranked snippets, just URLs | Ranked search (then scrape best hits) |
| One known static page | web_fetch / web_extract |
| What changed on this page since last week? | firecrawl_monitor |

## 4. VERIFICATION DISCIPLINE (the load-bearing part)

- **Primary over secondary** — every decision-driving claim gets live-verified
  (HTTP 200 checks, real endpoint responses, docs/PDFs read directly).
- **Cross-validation** — numbers checked across ≥2 independent sources.
- **Per-claim verdicts** — every claim recorded as **ADOPT / VERIFY / REJECT** with
  confidence levels, in the doc, not just asserted.
- **Written retractions** — wrong verdicts get corrected IN WRITING, never silently.
- **Unverifiable → UNVERIFIED / CONTINGENCY marker** with the reason (e.g. "free-tier
  limits unknown until signup") — never silently asserted, never omitted.
- **Contradicted → REJECT with evidence** recorded in the doc.
- **Known limits get recorded** — unreachable domains, no-API constraints; verification
  routes through mirrors.
- Academic discipline: abstracts read, not just titles.

## 5. ARTIFACTS & PERSISTENCE

- The researcher writes to the named path on disk. **Research is never chat-only.**
- Scraped content lands in artifact files cited by the RESEARCH doc (verification
  trail). Convention: a `.firecrawl/` working dir, kept out of git; **reuse before
  refetch** — check for existing data first.
- Adoption candidates flow into `docs/RESEARCH-QUEUE.md`; decisions into
  `DECISIONS.md` as D-numbers; run ledger in `RUN.md`.
- Commit with `[run <id>]` markers, orchestrator-only commits, push, verify remote
  HEAD moved.

## 6. QA & ABSORPTION

- **Disk verification before "done"** — SUCCEEDED ≠ done; read the actual file.
- Critic pass on substantive docs.
- Research is only **finished when its adoptables are absorbed** into the
  plan/ROADMAP/build queue. "Add it to plan" always triggers a disk capture, never a
  chat note.

---

## SOURCE MAPS — one menu for every research job

**The map is organised by what the question needs, never by subject.** Any research
job — competitive intel, product feasibility, a library or API behaviour question,
regulatory or compliance reading, market and community signal, academic backing for a
feature, regional or non-English evidence, biomedical or safety questions, design DNA —
draws from the same six layers. Subject matter does not gate a layer; the question type
picks the layers, and every layer obeys §4 verification discipline. Nothing below is
"for academic rounds only": a finance question, a competitor teardown and a clinical
question each walk ENUMERATE → FIND → READ → VERIFY, using whatever tools in each layer
fit.

**Dispatch rule:** the task text names the layer(s) and the concrete routes it expects,
plus the output home. It never narrows the menu to one subject area, and it never
presumes the researcher knows this file — the routes are copied in.

### L1 · ENUMERATE — establish what exists before concluding absence

| Resource | Use | Access |
|---|---|---|
| OpenAlex | Structured metadata, sweep-completeness checks, source ids for repositories and venues | API |
| Crossref | DOI truth, venue records, reference lists, funder/ORCID coverage | API |
| Semantic Scholar | Cross-domain discovery, citation context | API / direct |
| DBLP | CS venue completeness | API / direct |
| DOAJ | Is the journal genuinely open and vetted | API |
| **DOAPR** (COAR preprint directory) | Enumerate preprint venues, submission status, venue functions | `/repositories/` + facet pages |
| OSF provider API | Inventory and contents of 32 field/regional preprint servers | `api.osf.io/v2/providers/preprints/` |
| arXiv listings | What a field is publishing right now | direct / API |
| Firecrawl research index | Semantic paper search (arXiv, PubMed, bioRxiv, medRxiv) | `firecrawl_research_search_papers` |
| Repomix | Same sweep for code artefacts: pack a repo, grep first | MCP / `npx repomix` |

### L2 · FIND & TRIAGE — shortlist candidates cheaply, then screen

| Resource | Use | Access |
|---|---|---|
| Ranked web search | First move when no URL exists | you-search / SerpAPI / Jina |
| **Consensus** | Semantic search over 400M+ articles incl. 350M peer-reviewed; triage only | `api.consensus.app/v1/search` + `x-api-key` |
| **Elicit** | Screening, summary triage, systematic-review workflow (paid for API) | account / `ELICIT_API_KEY` |
| Google Scholar | Canonical paper behind a claim, citation counts | scraped carefully (no API) |
| **Papers With Code** | Method/code/leaderboard candidates | `paperswithcode.co` + REST `/api/v1/` |
| firecrawl_map / crawl | Find the right subpage, bulk-read a section | CLI / MCP |

Screening output from this layer is a *candidate list*, never a finding: every adopted
item is re-resolved through L4.

### L3 · READ & EXTRACT — get the actual body text

| Resource | Use | Access |
|---|---|---|
| firecrawl_scrape / parse | Clean content from JS pages and PDFs, local files too | CLI / MCP |
| web_fetch / web_extract | One known page, cheapest route | built-in |
| Europe PMC REST | Full-text biomedical literature and PMC IDs | `ebi.ac.uk/europepmc/webservices/rest` |
| **GXL Paperclip** | Full text of 11M+ papers, FDA/EMA documents, trials, patents, UniProt/PDB/ChEMBL as a filesystem | hosted MCP `paperclip.gxl.ai/mcp` (install needs approval) |
| Venue pages directly (JOSS, ACM DL, SSRN, SciEP) | The paper/summary where metadata is thin | direct |
| Jina Reader | Text extraction fallback | `r.jina.ai/<url>` + key |

### L4 · VERIFY & RESOLVE — identity, numbers, provenance (the load-bearing layer)

Follows the **trust ladder** below, in order, for anything that drives a decision.

| Resource | Use | Access |
|---|---|---|
| Primary vendor documentation | How a product/API actually behaves — outranks all else | direct |
| Official / institutional primaries | Exchange daily-official-list PDFs, central bank policy pages, national statistics portals | direct / PDF |
| Crossref + OpenAlex + ISSN/DOAJ | Confirm a venue, DOI, author, licence, indexing claims | API |
| Raw replication | Run the repo / hit the real endpoint / read the actual PDF | local |
| Competitor direct observation | Live teardown of landing pages, pricing, feature flows | scrape / interact |
| firecrawl_gov_search | US federal/state statutes, regulations, cases | CLI / MCP |

### L5 · IMPLEMENT & LINEAGE — methods, code, tooling lineage

| Resource | Use | Access |
|---|---|---|
| **JOSS** | What a research-software package is, its API, and the tagged repo it points at | joss.theoj.org / Crossref / OpenAlex |
| Papers With Code | Implementation-ready methods, benchmark tables | REST `/api/v1/` |
| GitHub + Repomix | Issues, PRs, READMEs, whole-codebase reading | MCP / `npx repomix` |
| firecrawl_developer_search | Library/API/error questions from issues, PRs, docs | CLI / MCP |
| ACM Digital Library | HCI / recsys venue papers | direct |

### L6 · DOMAIN GATEWAYS — subject or region specific entry points, usable by any job

| Gateway | Subject | Notes |
|---|---|---|
| SSRN · RePEc/IDEAS · NBER | Finance, economics, accounting | SSRN green-OA primary; Cloudflare 403s plain curl |
| AgEcon Search | Applied/agricultural/energy/environmental economics | full-text working and conference papers |
| AfricArXiv + regional OSF servers | African and regional scholarship | read via OSF API + OpenAlex; AfricArXiv submissions moved |
| SciEP / pubs.sciepub.com | NGX-specific regional finance papers | **conditional, citation-mining only** — see 4 Dec 2026 entry |
| Europe PMC · GXL Paperclip | Biomedical, clinical, regulatory, safety | wrapper ≠ citation |
| firecrawl_gov_search | Legal / regulatory | US-focused |
| Design references | Component catalogs, brand DESIGN.md trees | competitor design DNA |

### Non-academic trust order (applies inside every layer)

1. **Primary vendor documentation** — official API/platform docs read directly.
   Outranks everything else for product decisions.
2. **Official / institutional primary sources** — exchange daily-official-list PDFs,
   central bank policy pages, national statistics portals.
3. **Competitor direct observation** — live product teardowns (landing pages, pricing,
   feature flows).
4. **Competitor code** — GitHub repos packed via repomix; issues/PRs/READMEs.
5. **News & RSS** — market/news flow.
6. **Market & community signal** — Trustpilot reviews, platform self-reported metrics,
   GitHub stars/activity.
7. **User-supplied material = claims to verify, NOT truth** — each gets its own
   verification doc.
8. **General web search** — for questions without a known URL.
9. **Design references** — component catalogs, brand DESIGN.md trees — competitor
   design DNA and design-system fuel.

### Which layers a job starts from

| Research job | Start at | Notes |
|---|---|---|
| Competitive intel / product teardown | L4 trust ladder + L2 | vendor docs and live teardown first, news second |
| Feasibility of an API or integration | L4 + L5 | vendor docs, developer search, repomix |
| Library / API behaviour, error meaning, bug | L5 | `firecrawl_developer_search` beats a web page |
| Academic backing for a feature or claim | L1 → L2 → L3 → L4 | enumerate, screen, read the paper, then resolve numbers |
| Method or model selection | L2 + L5 | PWC / Semantic Scholar, then read the method section |
| Regional or non-English evidence (e.g. NGX, Nigerian firms) | L1 + L6 | OpenAlex + OSF + SSRN/RePEc; conditional venues with the citation-mining rule |
| Biomedical / clinical / regulatory / safety | L1 + L3 + L4 | research index, Europe PMC or Paperclip for full text, primaries for numbers |
| Legal or compliance reading | L4 + L6 | gov search, then the statute text itself |
| Market & community signal | L4 trust order items 5–6 | treat self-reported metrics as claims |
| Design DNA / redesign research | L6 design references + L2 | catalogs, brand DESIGN.md trees |
| Ongoing monitoring (pricing, changelogs, disclosures) | L4 | `firecrawl_monitor`, not repeated one-off scrapes |

**Layer ceiling rule, unchanged by subject:** L2 tools are finders, screening assistants
and directories. No finding is load-bearing until it has been read at L3 and resolved at
L4 with a per-claim verdict.

**Coverage annotations kept from the earlier Academic 8** so nothing was lost in the
restructure: arXiv `cs.CL / cs.AI / cs.IR` is this platform's NLP, embeddings, matching,
IR and LLM-structured-output spine; PubMed is the abstract-and-index route for
behavioural and human-factors literature and PMC/Europe PMC is its full-text route;
bioRxiv and medRxiv are the adjacent preprint routes and are inside the Firecrawl
research index; Google Scholar stays scrape-only (no API); OpenAlex and DBLP are the
completeness checks.

1. **Primary vendor documentation** — official API/platform docs read directly.
   Outranks everything else for product decisions.
2. **Official / institutional primary sources** — exchange daily-official-list PDFs,
   central bank policy pages, national statistics portals.
3. **Competitor direct observation** — live product teardowns (landing pages, pricing,
   feature flows).
4. **Competitor code** — GitHub repos packed via repomix; issues/PRs/READMEs.
5. **News & RSS** — market/news flow.
6. **Market & community signal** — Trustpilot reviews, platform self-reported metrics,
   GitHub stars/activity.
7. **User-supplied material = claims to verify, NOT truth** — each gets its own
   verification doc.
8. **General web search** — for questions without a known URL.
9. **Design references** — component catalogs, brand DESIGN.md trees — competitor
   design DNA and design-system fuel.

---

## CREDENTIALS

Search-service API keys (Firecrawl, Jina, SerpAPI) live in a protected env file
outside git (e.g. `~/.search-keys.env`, chmod 600) or in the harness's secure
config. Usage patterns:

- **Jina Reader:** `https://r.jina.ai/<url>` with `Authorization: Bearer $JINA_API_KEY`.
- **SerpAPI:** `https://serpapi.com/search.json?engine=google&q=...&api_key=$SERPAPI_KEY`.
- **Firecrawl:** key in the MCP auth header (hosted) or `FIRECRAWL_API_KEY` env (CLI).

**Never commit keys to any repo. Never paste keys into agent chat when a file route
exists.**

---

## SOURCE-TIER ADDENDUM (dated)

- **4 Dec 2026 — pubs.sciepub.com / sciepub.com (Science and Education Publishing, Crossref member 4952): CONDITIONAL ADOPT at citation-mining / regional-domain-evidence tier ONLY.** Use it to discover NGX-specific finance papers and mine bibliographies for canonical versions; never load-bearing without a second independent source or raw NGX replication. Grounds: Beall's List entry; 0 DOAJ-indexed journals despite FAQ claim; Journal of Finance and Accounting has no Editor-in-Chief; 0% Crossref metadata coverage; some article DOIs unregistered (10.12691/jfa-6-1-4 404 in Crossref + handle system) — cite such papers by URL, not DOI. Evidence: /workspace/equityscout/research/20261204-sciepub-domain-assessment/FINDINGS.md (researcher run d609c079).
- **4 Dec 2026 — finance supplement to the academic source map (user-approved, EquityScout D52):** SSRN (primary green-OA venue for accounting/finance; Cloudflare 403s automated `curl`, use browser extraction or DOI resolution; OpenAlex indexes SSRN preprints for citation counts), RePEc/IDEAS (working-paper metadata and search), NBER working papers (abstracts + selected OA PDFs). Finance/economics research rounds consult these alongside the canonical 8.
- **8 Dec 2026 — Journal of Open Source Software (JOSS), https://joss.theoj.org/papers (user-approved): ADOPT at the software-identification / implementation-lineage tier ONLY.** Live-verified 8 Dec 2026: peer-reviewed OA journal for research software packages, running since 2016; Open Journals (NumFOCUS-sponsored), OSI affiliate; ISSN 2475-9066; no APC and no other charges (DOAJ `has_apc: false`); CC BY 4.0 with author-retained copyright; DOI prefix `10.21105/joss.NNNNN`; open peer review (DOAJ `review_process: "Open peer review"`) with the review thread public on GitHub; ~12 weeks to publication. Currently active: Crossref journal record 3,741 DOIs (395 issued 2026 YTD, 529 in 2025, 550 in 2024); OpenAlex source `S4210214273` = 3,833 works, all OA, h-index 155, 2-yr mean citedness 4.44, 182,345 cited-by.
  - **Discovery route:** joss.theoj.org search → Crossref (`api.crossref.org/journals/2475-9066/works`, or DOI resolution) → OpenAlex source `S4210214273` (already canonical). Treat presence in the Firecrawl research paper index as **UNVERIFIED** (that corpus is listed as arXiv/PubMed/bioRxiv/medRxiv): query the venue directly, do not assume the index covers it.
  - **Why it is NOT an authority signal:** not indexed in Scopus or Web of Science (JOSS's own editors state repeated applications have not succeeded); indexed in ADS, DBLP, DOAJ (since 2016) and OpenAlex `listed_in` = cwts-core, ddh, doaj, jufo-1, ki-jl-1, norway-1, vabb-shw.
  - **Metadata caveat:** Crossref deposits 0% abstracts for this venue — the summary must be read from the paper page/PDF itself, never inferred from the metadata record. ORCID 97% and reference lists 100% coverage on current deposits, so bibliography mining is reliable.
  - **Evidence ceiling:** JOSS papers are short software descriptions (no experimental/benchmark section). They establish that a package exists, what its API does, and its intended use, and each links a tagged repository release (Crossref `resource-links` 100% on current deposits) — use them for package identification, method lineage, and as the pointer into the repo (pair with Repomix repo study). **Never load-bearing for a quantitative, accuracy, or performance claim.**

- **14–15 Dec 2026 — Papers With Code: the .com row is retired; the live site is paperswithcode.co (row updated).** Meta retired paperswithcode.com on 24 July 2025; it now resolves to `huggingface.co/papers/trending` (verified 14 Dec 2026, 200 after redirect). The rebuild is run by Hugging Face's open-source team — Apache-2.0 code at `github.com/huggingface/paperswithcode`, announced May 2026 — and its README names **https://paperswithcode.co** as the live site (verified: 200, "Papers with Code — Trending research and open source"). Stack and routes: hybrid lexical (`pg_trgm`) + semantic (`pgvector`) retrieval over PostgreSQL 16; **public REST API under `/api/v1/`** with OpenAPI docs at `/docs`, kept compatible with the original `paperswithcode-client`; automated daily imports from Hugging Face, arXiv, GitHub and public leaderboards. The frozen CC BY-SA `paperswithcode-data` dump still holds the 2016–2025 leaderboards. **Caveat:** AI/CS-only coverage, and leaderboard/SOTA rows are self-reported or auto-imported — a benchmark claim from PWC must be re-read from the paper or the linked repo before adoption.

- **15 Dec 2026 — Consensus (consensus.app): ADOPT at discovery / screening tier ONLY.** AI academic search over 400M+ scholarly articles including 350M peer-reviewed, full-text matched where held; single REST endpoint `GET https://api.consensus.app/v1/search` with header `x-api-key`; keys are created from a signed-in API & MCP dashboard; supports `exclude_preprints`; the semantic relevance score is returned only for the top 50 results; MCP client supported. Corpus is proprietary and the ranking is closed, and its content overlaps heavily with Semantic Scholar (their announced partnership) — so Consensus is a **finder, never evidence**: re-resolve anything adopted through DOI → OpenAlex/Crossref/venue before citing, and expect no load-bearing weight on its own. Plan limits and pricing were not verified this round — confirm before a paid round. Key goes in the protected env file (`~/.search-keys.env`, chmod 600) per CREDENTIALS; never into chat or a repo.

- **15 Dec 2026 — Elicit (elicit.com): ADOPT at screening / triage tier ONLY.** Free Basic tier (verified): unlimited search across 138M+ papers, unlimited summaries, unlimited chat with full-text papers, sources shown for answers, Zotero import. The API and MCP (Search, Extraction, and the Systematic Review API that runs search → screening → extraction → report) **require a paid plan** — `ELICIT_API_KEY` from elicit.com/settings. Two hard limits: its summaries and extraction tables are model output, not the paper, so they triage only and the source paper must be read before any claim; and the product is account-gated, so anonymous automated fetch will not work — use a logged-in browser session or the paid API.

- **15 Dec 2026 — "Paperclip" is three different things. Two are research resources; one is not.**
  - **Paperclip by GXL (paperclip.gxl.ai, repo `gxl-ai/paperclip`): ADOPT as a full-text reading / evidence-extraction tool, biomedical + regulatory scope.** CLI, Python SDK (`gxl_paperclip`) and a hosted MCP server at `https://paperclip.gxl.ai/mcp` over one corpus: 11M+ full-text papers (PMC, bioRxiv, medRxiv, arXiv), 225K+ FDA/regulatory documents, 1M+ clinical trials, 170M+ patent publications, 150M+ abstracts, plus UniProt, PDB and ChEMBL. Every document is a directory with full text, sections, figures and supplements on a virtual filesystem at `/papers/`; natural-language or regex search, `map` for AI reading over result sets, SQL against the corpus, and standard Unix pipes (grep/awk/sed/jq). Value here: full-text reading and quoting without scraping paywalled or JS-heavy pages. **Cautions:** local install is `curl -fsSL https://paperclip.gxl.ai/install.sh | bash` with account auth (`~/.paperclip`) — Gate 9 review plus explicit user approval before installing on this harness; the hosted-MCP route needs no install. Cite the underlying PMC/bioRxiv/arXiv IDs, never the wrapper. Corpus is biomedical-heavy: it supplements the CS venues, it does not replace them.
  - **Paperclip MCP server (`matsjfunke/paperclip`, MIT): the provider list is ADOPTED, the server itself is optional.** It searches arXiv, OSF Preprints and OpenAlex plus ~30 field and regional preprint servers, and its value is exactly that provider list — the only mapped route into African and regional preprint servers. Its hosted endpoint (`paperclip.matsjfunke.com/mcp`) is retired and the project expects you to self-host on a VPS; since the same providers are reachable without it (see the preprint-server entry below, verified 15 Dec 2026), do not take on a self-hosted service for this. Self-hosting is a standing infra decision for the user (policy-fit: stdlib-first, Postgres, no Docker), not something to smuggle into a run.
  - **Paperclip (paperclip.ing, `paperclipai/paperclip` / `paperclip-labs/paperclip`, MIT): REJECT for the academic source map.** It is not a papers resource at all — a Node.js server and React UI for orchestrating a team of AI agents (goals, org chart, budgets, cost tracking; "if OpenClaw is an employee, Paperclip is the company"). The "PaperClip v1" listing on theresanaiforthat points at this same agent-orchestration project, which is why it surfaced in a literature-tool search. Evaluate it separately if agent orchestration tooling is ever under review.

- **15 Dec 2026 — preprint-server roster (regional / field servers): ADOPT at discovery tier, reached through OpenAlex + the OSF API — no new service required.**
  - **Already canonical, no change:** arXiv, PubMed/PMC and bioRxiv/medRxiv are all in the Academic 8. The full-text PMC route is worth naming explicitly: Europe PMC REST (`https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=...&format=json`) returns PMC IDs and metadata — live-checked 15 Dec 2026 with 21 hits on "Nigeria stock exchange".
  - **Machine routes for the rest (all verified 15 Dec 2026):** inventory `GET https://api.osf.io/v2/providers/preprints/` (32 preprint providers, authoritative); per-server `GET https://api.osf.io/v2/providers/preprints/<id>/preprints/` (e.g. AfricArXiv → 479 items); OpenAlex `sources?search=<server>` for a stable source id, then works filtered on that source. Work counts read live from OpenAlex: **PsyArXiv 24,282 · SocArXiv 12,925 · EarthArXiv 3,344 · Thesis Commons 3,084 · AfricArXiv 1,450 · MediArXiv 365 · IndiaRxiv 106 · NutriXiv 46** (all `type: repository`, none DOAJ-indexed).
  - **Regional relevance (pairs with the SciEP/SSRN finance additions):** AfricArXiv is the pan-African one. Live 15 Dec 2026: `africarxiv.org` responds 200 ("AfricArXiv – The African Research Repository") and its submission route now points to **`https://repository.africarxiv.org/`**, a Dataverse instance run with UbuntuNet Alliance; OSF's AfricArXiv collection is closed to new submissions but stays readable through the API. `repository.africarxiv.org` did **not** resolve from this harness (DNS) — verify with browser tools before a run relies on it, and if it works, the Dataverse REST API under `/api/search` is the query route.
  - **Status of the named servers from this harness, 15 Dec 2026.** Reachable (200): `africarxiv.org`, `indiarxiv.org`, `mediarxiv.org`, `psyarxiv.com`, `thesiscommons.org`, `eartharxiv.org`, `sportrxiv.org`, `engrxiv.org`, `edarxiv.org`, `frenxiv.org`, `ecsarxiv.org`, `biohackrxiv.org`, `paleorxiv.org`, `agrixiv.org`, plus every `osf.io/preprints/<id>` page. Not resolving from here — **UNVERIFIED, do not list as active without a browser check:** `nutrixiv.org`, `marxiv.org` (connect failure), `mindrxiv.org`, `researchaz.org`, `agrirxiv.org`, and `arabixiv.org`, whose TLS certificate actually serves `biohackrxiv.org` — a stale-domain signal, so treat "ArabXiv" as Arabixiv-at-OSF only. Naming note: OSF's provider ids are `arabixiv`, `lawarxiv` (its page is `osf.io/preprints/lawarchive/`), `inarxiv` (INA-Rxiv), `lissa`, `newaddictionsx`, `focusarchive`, `acctrt`, `coppreprints`, `bodoarxiv`.
  - **Evidence rule unchanged:** every one of these is a preprint or repository, not a peer-reviewed venue — preprint caveat, verify before load-bearing use, and cite the DOI/handle the server assigns, not an aggregated snippet.

- **15 Dec 2026 — DOAPR, COAR Directory of Open Access Preprint Repositories (https://doapr.coar-repositories.org/repositories/): ADOPT as the directory / venue-enumeration route, never as a paper source.** Live-verified 15 Dec 2026: maintained by COAR with CCSD (site built by Antleaf), content licensed CC BY 4.0, and the deploy stamp on every page reads 27 Nov 2026 — so it is current, not a dead aggregator. Inventory at that snapshot: **92 repositories — Open 83, Closed to Submission Only 9, Closed and Inaccessible 0**, faceted by Status, Function (15 functions, e.g. Indexing/Search on 74, Metrics on 84), Disciplines (32 multidisciplinary), Countries (21) and Integrated Services (OSF Preprints Discover, arXivist, scanR, Meta).
  - **Pipeline role:** venue selection and status triage. Before a researcher run spends trips on a preprint server, check it here for submission state and its moderation / peer-review / indexing functions; it is also the cross-check against any hand-listed server roster. Routes: the flat table `/repositories/` (name + status + description) and the facet pages `/statuses/<slug>/`, `/disciplines/<slug>/`, `/countries/<slug>/`, `/functions/<slug>/`, `/services/<slug>/`.
  - **Verified cross-checks against 14–15 Dec 2026 findings:** Arabixiv is listed **Closed to Submission Only**, which matches the stale-certificate signal recorded above; AgriRxiv is listed **Open**, so the OSF AgriXiv successor venue is live even though `agrirxiv.org` did not resolve from this harness — recheck with browser tools before treating it as queryable; AfricArxiv, arXiv, bioRxiv, Authorea are all present, and **AgEcon Search** (full-text working/conference papers in applied economics, agricultural, consumer, energy, environmental and resource economics) is a useful adjacent venue for the finance map.
  - **Coverage limits, why it is not primary here:** only 21 countries appear — United States 41, United Kingdom 12, Germany 10, and a single African entry (Kenya, which resolves to AAS Open Research, not an African-run server); `/countries/nigeria/` is 404. For Nigerian and African material the primary routes stay OpenAlex repository sources, the OSF provider API and the SSRN/RePEc additions.
  - **Evidence rule unchanged:** DOAPR holds metadata about servers, not papers, and a listing is not vetting. Use it to pick where to look; the citation is still the item's own DOI/handle at the server.
