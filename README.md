# Hi, I'm Sirong Zeng (曾思融)

I build AI agents that query business systems and trace answers back to their sources. I'm studying Internet of Things Engineering at Nanjing University of Finance and Economics, graduating in 2027.

**Seeking AI agent and LLM application development internships.** Available five days a week.

## [MyEMS Copilot](https://github.com/ZengSirong/myems-copilot) · 能源管理问答助手

Ask “计量表 1 在 2026 年 11 月用了多少电？” and inspect how the assistant resolves the meter ID, calls a read-only MCP tool and plots daily consumption. The [offline demo](https://github.com/ZengSirong/myems-copilot#快速启动) uses nine replay tools and needs no API key.

**How do you call the right tool when you don't yet have its required IDs?** I used the schemas of 173 tools to identify prerequisite lookups and add them to BM25 search results.

In [36 synthetic replay tasks](https://github.com/ZengSirong/myems-copilot/blob/main/eval/cross_v3/live_report.md), Qwen4-Max completed **35 of 36** tool chains with dependency expansion, compared with **19 of 36** using the same number of BM25 candidates. The extra steps increased total token use by 54%.

[Source code](https://github.com/ZengSirong/myems-copilot) · [Evaluation protocol](https://github.com/ZengSirong/myems-copilot/blob/main/eval/cross_v3/protocol.md) · [CI runs](https://github.com/ZengSirong/myems-copilot/actions)

## Open source

I contributed nine merged pull requests to [MyEMS](https://gitee.com/myems/myems), including [SVG previews](https://gitee.com/myems/myems/pulls/756) and [fixes for store coordinates](https://gitee.com/myems/myems/pulls/699).

## Research

[**IC-LoRA: Identifier-Conditioned LoRA for Storage-Efficient Cross-Lingual Adaptation**](https://doi.org/10.1016/j.neucom.2026.135621)  
*Neurocomputing*, second author. I reproduced seven baselines and contributed to ablation studies and statistical validation.

## Tools I use

- **Agents and retrieval** — LangGraph, MCP, function calling, RAG, BM25
- **Applications** — Python, FastAPI, React, TypeScript, MySQL, SQLite
- **Testing and delivery** — pytest, GitHub Actions, Linux
