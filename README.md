![Vladic — AI tooling & open source. Selected patch: CodeBurn #2197, merged December 30, 2026](assets/field-notes.svg)

I’m Vladic. I build AI tools, experiment with agent workflows and help improve open-source software. I’m particularly interested in making AI more accessible and affordable.

[AI Free Radar](https://global-ai-free-radar.vercel.app/en) · [X](https://x.com/Vladic_ETH) · [Threads](https://www.threads.com/@vladic_zsc) · [Telegram](https://t.me/myzavodai)

## Accepted upstream

**6 projects · 4 directly merged PRs · 2 maintainer-applied fixes**

| Project | What changed | Evidence |
| :--- | :--- | :--- |
| **[Feynman](https://github.com/Companion-Inc/feynman)** | Honor HTTP-date `Retry-After` headers across research connectors; included in the v0.5.94 release PR with attribution. | [#429](https://github.com/Companion-Inc/feynman/pull/429#issuecomment-8224086068) · [#430](https://github.com/Companion-Inc/feynman/pull/430) · **Maintainer-applied** |
| **[CodeBurn](https://github.com/getagentseal/codeburn)** | Report the actual bounded date range for `--to`-only CLI exports. | [#2197](https://github.com/getagentseal/codeburn/pull/2197) · **Merged** |
| **[arXiv MCP Server](https://github.com/blazickjp/arxiv-mcp-server)** | Preserve original character offsets during case-insensitive Unicode paper searches; released in v0.8.5. | [#326](https://github.com/blazickjp/arxiv-mcp-server/pull/326) · **Merged** |
| **[gptme](https://github.com/gptme/gptme)** | Dataset exports now match session IDs such as `release[2]` literally in Git history, instead of treating brackets as a regex. | [#7649](https://github.com/gptme/gptme/pull/7649) · **Merged** |
| **[Unstructured](https://github.com/Unstructured-IO/unstructured)** | Preserve bold and italic text metadata inside nested DOCX tables. | [#5068](https://github.com/Unstructured-IO/unstructured/pull/5068) · **Merged** |
| **[Smooth](https://github.com/fursonek/smooth)** | Recognize copied HTTP(S) links regardless of scheme casing. | [#1428](https://github.com/fursonek/smooth/pull/1428#issuecomment-8175793227) · **Maintainer-applied** |

Selected validation: Feynman (458 tests), CodeBurn (40 focused tests, no new full-suite failures), arXiv MCP Server (660 offline tests), gptme (213 related tests). Feynman and Smooth maintainers incorporated the fixes separately rather than merging the submitted PRs.

<sub>Verified December 30, 2026. [Merged pull requests](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Amerged) · [Open pull requests](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Aopen)</sub>

## Currently building

### [Global AI Free Radar ↗](https://global-ai-free-radar.vercel.app/en)

A global, multilingual directory of free AI APIs, model credits and useful AI tools. The goal is to make real limits, eligibility and setup instructions understandable without digging through dozens of pricing pages.

## Contributions in review

20 open proposals across AI agents, retrieval, model integrations and developer tools. These fixes have been submitted, not yet accepted.

<details>
<summary>View the complete contribution register (20 open PRs)</summary>

| Project | Proposed fix | PR |
| :--- | :--- | :--- |
| LlamaIndex | Preserve Obsidian wikilink ordering across indexing runs | [#25193](https://github.com/run-llama/llama_index/pull/25193) |
| CCPM | Correct epic parallel markers and in-progress counts | [#1034](https://github.com/automazeio/ccpm/pull/1034) |
| Rerankers | Fix optional LangChain integration and adapter import | [#104](https://github.com/AnswerDotAI/rerankers/pull/104) |
| LightRAG | Preserve UTF-8 CLI JSON in non-UTF-8 environments | [#5715](https://github.com/HKUDS/LightRAG/pull/5715) |
| Exa Python SDK | Handle missing page text in wrapped OpenAI calls | [#316](https://github.com/exa-labs/exa-py/pull/316) |
| mcpo | Discover MCP tools across every listing page | [#349](https://github.com/open-webui/mcpo/pull/349) |
| Vectara Ingest | Select native Docker architecture on Linux ARM64 | [#389](https://github.com/vectara/vectara-ingest/pull/389) |
| Dex | Distinguish same-named warehouse relations in drift reports | [#2155](https://github.com/exmergo/dex/pull/2155) |
| Cost Xray | Include agent adapters in wheel installations | [#71](https://github.com/tigerless-labs/cost-xray/pull/71) |
| Paper Search MCP | Preserve distinct DBLP record identifiers | [#176](https://github.com/openags/paper-search-mcp/pull/176) |
| Code Index MCP | Include untracked files in Git search while respecting ignore rules | [#144](https://github.com/johnhuang316/code-index-mcp/pull/144) |
| Hermes Agent Self-Evolution | Read UTF-8 BOM in skill routing and loading | [#618](https://github.com/NousResearch/hermes-agent-self-evolution/pull/618) |
| AntV MCP Server Chart | Avoid retaining signal listeners per MCP connection | [#335](https://github.com/antvis/mcp-server-chart/pull/335) |
| Agent Memory | Keep indented code out of section headings | [#152](https://github.com/tigerless-labs/agent-memory/pull/152) |
| Google Search Console MCP | Preserve ungrouped totals when grouped analytics rows are empty | [#91](https://github.com/AminForou/mcp-gsc/pull/91) |
| Forge | Avoid duplicate context warnings when multiple thresholds are crossed | [#191](https://github.com/antoinezambelli/forge/pull/191) |
| CoreCoder | Distinguish shell exit status from tool output in session analysis | [#202](https://github.com/he-yufeng/CoreCoder/pull/202) |
| pdfctx | Preserve fenced Markdown code until a valid closing marker | [#32](https://github.com/StanislavV01/pdfctx/pull/32) |
| cli-continues | Fall back to a file reference for oversized POSIX prompts | [#99](https://github.com/yigitkonur/cli-continues/pull/99) |
| last30days-skill | Correct UTC dates for offset-bearing job postings | [#2074](https://github.com/mvanhorn/last30days-skill/pull/2074) |

</details>

<details>
<summary>Bug reports and closed proposals</summary>

**Open reports:** [Docling MCP #173](https://github.com/docling-project/docling-mcp/issues/173), [Vectara Ingest #388](https://github.com/vectara/vectara-ingest/issues/388).

**Resolved report:** [RAGFlow #24314](https://github.com/infiniflow/ragflow/issues/24314) — session name refresh after rename; fixed by another contributor in [#24330](https://github.com/infiniflow/ragflow/pull/24330). This report is not counted as an accepted PR.

**Closed without acceptance:** [T3 Code #67591](https://github.com/pingdotgg/t3code/pull/67591), superseded by an upstream fix; [dateparser #1707](https://github.com/scrapinghub/dateparser/pull/1707), closed without merging.

</details>

---

<sub>28 tracked external PRs: 4 merged · 2 applied manually · 20 open · 2 closed without acceptance. Contributions are AI-assisted, with validation and limitations reported in each PR; upstream maintainers decide what is accepted.</sub>
