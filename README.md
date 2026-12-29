# Vladic / engineering in the open

**AI builder · Open-source contributor · Developer tooling**

I build practical AI tools and investigate bugs in the software that powers them. My focus is on making AI accessible, useful and affordable — from agent workflows to everyday applications.

[AI Free Radar](https://global-ai-free-radar.vercel.app/en) · [X / Twitter](https://x.com/Vladic_ETH) · [Threads](https://www.threads.com/@vladic_zsc) · [Telegram](https://t.me/myzavodai)

![Open Source Control Room — 18 submitted PRs, 1 merged, 1 applied by maintainer, 14 open, 2 closed](assets/oss-control-room.svg)

> **The register above is a verified snapshot (29 Dec 2026), not a live feed.** A merged PR, a maintainer-applied fix and an open proposal are distinct outcomes. [Browse my public merged PRs](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Amerged) · [Browse open PRs](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Aopen).

## 01 / Shipped upstream

| Project | User-visible impact | Evidence |
| :--- | :--- | :--- |
| **[Unstructured](https://github.com/Unstructured-IO/unstructured)** | Nested DOCX tables now retain bold and italic metadata during parsing. | [#5068 — MERGED](https://github.com/Unstructured-IO/unstructured/pull/5068) · 491 focused tests passed |
| **[Smooth](https://github.com/fursonek/smooth)** | Copied HTTP(S) links work regardless of scheme casing, without rewriting the URL. | [#1428 — APPLIED BY MAINTAINER](https://github.com/fursonek/smooth/pull/1428#issuecomment-8175793227) · 274 Windows tests passed |

Smooth's maintainer confirmed the change is on main and planned for v0.7.0. Its PR was not marked merged.

## 02 / Under review

**AI agents & developer experience**

| Project | What I fixed | Upstream PR |
| :--- | :--- | :--- |
| [gptme](https://github.com/gptme/gptme) | Dataset exports no longer lose sessions with regex metacharacters in IDs. | [#7649](https://github.com/gptme/gptme/pull/7649) · 213 related tests; 169 independent reviewer tests |
| [CodeBurn](https://github.com/getagentseal/codeburn) | Reporting date ranges now use the same resolved start date as the exported data. | [#2197](https://github.com/getagentseal/codeburn/pull/2197) · 40 focused tests; build passed; no new full-suite failures |
| [Cost Xray](https://github.com/tigerless-labs/cost-xray) | Included missing agent adapters in wheel installations. | [#71](https://github.com/tigerless-labs/cost-xray/pull/71) · 319 tests on each of three Python versions |
| [CCPM](https://github.com/automazeio/ccpm) | Corrected task reporting and parallel execution counts. | [#1034](https://github.com/automazeio/ccpm/pull/1034) |
| [Dex](https://github.com/exmergo/dex) | Distinguished same-named warehouse relations in dbt impact reports. | [#2155](https://github.com/exmergo/dex/pull/2155) |

**Model Context Protocol & integrations**

| Project | What I fixed | Upstream PR |
| :--- | :--- | :--- |
| [Code Index MCP](https://github.com/johnhuang316/code-index-mcp) | Git search includes newly created files while respecting ignore rules. | [#144](https://github.com/johnhuang316/code-index-mcp/pull/144) · 383 passed, 5 skipped |
| [mcpo](https://github.com/open-webui/mcpo) | Discovered tools across all pages of MCP tool listings. | [#349](https://github.com/open-webui/mcpo/pull/349) |
| [Paper Search MCP](https://github.com/openags/paper-search-mcp) | Preserved canonical DBLP identifiers for distinct papers. | [#176](https://github.com/openags/paper-search-mcp/pull/176) · 1,070 deterministic tests |
| [arXiv MCP Server](https://github.com/blazickjp/arxiv-mcp-server) | Returned the original Unicode text offsets and correct section attribution. | [#326](https://github.com/blazickjp/arxiv-mcp-server/pull/326) · 660 tests |

**Retrieval, models & infrastructure**

| Project | What I fixed | Upstream PR |
| :--- | :--- | :--- |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Preserved deterministic Obsidian wikilink ordering across indexing runs. | [#25193](https://github.com/run-llama/llama_index/pull/25193) |
| [Exa Python SDK](https://github.com/exa-labs/exa-py) | Handled missing and null page text in OpenAI-compatible tool responses. | [#316](https://github.com/exa-labs/exa-py/pull/316) · 849 unit tests |
| [LightRAG](https://github.com/HKUDS/LightRAG) | Preserved UTF-8 JSON output through a non-UTF-8 terminal. | [#5715](https://github.com/HKUDS/LightRAG/pull/5715) |
| [Rerankers](https://github.com/AnswerDotAI/rerankers) | Fixed the optional LangChain integration and adapter import. | [#104](https://github.com/AnswerDotAI/rerankers/pull/104) |
| [Vectara Ingest](https://github.com/vectara/vectara-ingest) | Selected the correct Docker image for Linux ARM64. | [#389](https://github.com/vectara/vectara-ingest/pull/389) |

<details>
<summary>Open bug reports &amp; closed proposals</summary>

**Open reports:** [Docling MCP #173](https://github.com/docling-project/docling-mcp/issues/173), [RAGFlow #24314](https://github.com/infiniflow/ragflow/issues/24314), [Vectara Ingest #388](https://github.com/vectara/vectara-ingest/issues/388).

**Closed without acceptance:** [T3 Code #67591](https://github.com/pingdotgg/t3code/pull/67591), superseded by an upstream fix; [dateparser #1707](https://github.com/scrapinghub/dateparser/pull/1707), closed by maintainers. Neither is counted as a merge.

</details>

## 03 / Building

### [Global AI Free Radar ↗](https://global-ai-free-radar.vercel.app/en)

A global directory for finding free AI APIs, model credits, tools and open-source alternatives, with source-backed offers and practical instructions.

**Stack:** Python · TypeScript · JavaScript · Next.js · Flask · MCP · LLM integrations · Solidity / EVM

## 04 / How I contribute

```text
reproduce the problem  →  check upstream & project rules
write a focused fix   →  run regression tests and relevant checks
describe limitations  →  submit for human maintainer review
```

I use AI-assisted development, report the actual validation performed, and distinguish proposed fixes from changes that maintainers have accepted. Useful software matters more than a green contribution graph.

---

**Built with curiosity. Tested with evidence. Shipped with maintainer review.**
