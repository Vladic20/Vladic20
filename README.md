![Vladic — AI tooling & open source. Selected patch: gptme #7649, merged 29 December 2026](assets/field-notes.svg)

I’m Vladic. I build AI tools, experiment with agent workflows and help improve open-source software. I’m particularly interested in making AI more accessible and affordable.

[AI Free Radar](https://global-ai-free-radar.vercel.app/en) · [X](https://x.com/Vladic_ETH) · [Threads](https://www.threads.com/@vladic_zsc) · [Telegram](https://t.me/myzavodai)

## Accepted upstream

**3 projects · 2 merged PRs · 1 maintainer-applied fix**

| Project | What changed | Evidence |
| :--- | :--- | :--- |
| **[gptme](https://github.com/gptme/gptme)** | Dataset exports now match session IDs such as `release[2]` literally in Git history, instead of treating brackets as a regex. | [#7649](https://github.com/gptme/gptme/pull/7649) · **Merged** |
| **[Unstructured](https://github.com/Unstructured-IO/unstructured)** | Preserved bold and italic text metadata inside nested DOCX tables. | [#5068](https://github.com/Unstructured-IO/unstructured/pull/5068) · **Merged** |
| **[Smooth](https://github.com/fursonek/smooth)** | Fixed recognition of copied HTTP(S) links with mixed-case schemes. | [#1428](https://github.com/fursonek/smooth/pull/1428#issuecomment-8175793227) · **Applied on main** |

The gptme change passed 213 related tests and 169 independently run reviewer tests. Unstructured passed 491 focused tests; Smooth passed 274 Windows tests. Smooth’s maintainer confirmed the fix was applied manually, not merged through the PR.

<sub>Verified December 29, 2026. [Merged pull requests](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Amerged) · [Open pull requests](https://github.com/pulls?q=is%3Apr+author%3AVladic20+is%3Aopen)</sub>

## Currently building

### [Global AI Free Radar ↗](https://global-ai-free-radar.vercel.app/en)

A global, multilingual directory of free AI APIs, model credits and useful AI tools. The goal is to make real limits, eligibility and setup instructions understandable without digging through dozens of pricing pages.

## Contributions in review

13 open proposals across AI agents, retrieval, model integrations and developer tools. These fixes have been submitted, not yet accepted.

<details>
<summary>View the complete contribution register (13 open PRs)</summary>

| Project | Proposed fix | PR |
| :--- | :--- | :--- |
| CodeBurn | Correct date-range labels for to-only reports | [#2197](https://github.com/getagentseal/codeburn/pull/2197) |
| Code Index MCP | Include untracked files in Git search while respecting ignore rules | [#144](https://github.com/johnhuang316/code-index-mcp/pull/144) |
| Paper Search MCP | Preserve distinct DBLP record identifiers | [#176](https://github.com/openags/paper-search-mcp/pull/176) |
| arXiv MCP Server | Return original Unicode offsets in paper searches | [#326](https://github.com/blazickjp/arxiv-mcp-server/pull/326) |
| Cost Xray | Include agent adapters in wheel installations | [#71](https://github.com/tigerless-labs/cost-xray/pull/71) |
| LlamaIndex | Stable Obsidian wikilink ordering across indexing runs | [#25193](https://github.com/run-llama/llama_index/pull/25193) |
| CCPM | Correct epic parallel markers and in-progress counts | [#1034](https://github.com/automazeio/ccpm/pull/1034) |
| Rerankers | Fix optional LangChain integration and adapter import | [#104](https://github.com/AnswerDotAI/rerankers/pull/104) |
| LightRAG | Preserve UTF-8 CLI JSON in non-UTF-8 environments | [#5715](https://github.com/HKUDS/LightRAG/pull/5715) |
| Exa Python SDK | Handle missing/null page text in wrapped OpenAI calls | [#316](https://github.com/exa-labs/exa-py/pull/316) |
| mcpo | Discover MCP tools across every listing page | [#349](https://github.com/open-webui/mcpo/pull/349) |
| Vectara Ingest | Select native Docker architecture on Linux ARM64 | [#389](https://github.com/vectara/vectara-ingest/pull/389) |
| Dex | Distinguish same-named warehouse relations in drift reports | [#2155](https://github.com/exmergo/dex/pull/2155) |

</details>

<details>
<summary>Bug reports and closed proposals</summary>

**Open reports:** [Docling MCP #173](https://github.com/docling-project/docling-mcp/issues/173), [RAGFlow #24314](https://github.com/infiniflow/ragflow/issues/24314), [Vectara Ingest #388](https://github.com/vectara/vectara-ingest/issues/388).

**Closed without acceptance:** [T3 Code #67591](https://github.com/pingdotgg/t3code/pull/67591), superseded by an upstream fix; [dateparser #1707](https://github.com/scrapinghub/dateparser/pull/1707), closed without merging.

</details>

---

<sub>18 submitted PRs: 2 merged · 1 applied manually · 13 open · 2 closed without acceptance. Contributions are AI-assisted, with validation and limitations reported in each PR; upstream maintainers decide what is accepted.</sub>
