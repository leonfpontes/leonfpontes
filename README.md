<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Leonardo Pontes · AI Engineer. LLM agents, MCP, Graph RAG and evals. AI agents that do real work, measured.">
</picture>
</p>

I build AI agents that do real work, and I measure them: LLM agents connected to tools through the
Model Context Protocol (MCP), retrieval over company knowledge, and evaluations that show what actually
works. Before AI engineering I worked as a product owner and PMO lead, and I founded GiraHub, a
multi-tenant SaaS in production. Remote, from Ribeirão Preto, Brazil (UTC-3).

## Projects

Each repository publishes its evaluation in the README, with a live demo.

### [Atlas · Design System MCP Server](https://github.com/leonfpontes/atlas-ds-mcp)

Gives coding agents the tokens, components and usage rules of a design system, and checks the screens
they write.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metric-atlas-dark.png">
  <img src="assets/metric-atlas-light.png" width="400" alt="23.3% → 98.3%: valid screens, without Atlas and with the lookups">
</picture>
</p>

Valid screens: 23.3% without Atlas, 98.3% with the lookups alone, 100% with the full server.

<a href="https://atlas-ds-mcp.vercel.app"><img src="assets/atlas-demo.gif" width="100%" alt="The agent asks Atlas to check a screen: validate_screen finds 4 issues, the agent looks up the components, fixes the code and checks again: 0 issues."></a>

**[Code](https://github.com/leonfpontes/atlas-ds-mcp)** · **[Live demo](https://atlas-ds-mcp.vercel.app)**

<br>

### [Agent Dev Crew](https://github.com/leonfpontes/agent-dev-crew)

Runs a crew of agents (PO, Engineer, Reviewer, QA) from a feature request to a tested diff, with a human
approval gate and the cost of every step.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metric-crew-dark.png">
  <img src="assets/metric-crew-light.png" width="400" alt="100% vs 88%: requests passing all hidden tests, one agent and the four-role crew">
</picture>
</p>

Measured against one agent, the single agent won: it passed 100% of requests against 88%, at about half
the cost.

<a href="https://agent-dev-crew.vercel.app"><img src="assets/crew-demo.gif" width="100%" alt="A run from the terminal to the human gate, the trace filling step by step with a fix loop, the diff with 6 of 6 hidden tests passing, and the lesson the retro proposes for the playbook."></a>

**[Code](https://github.com/leonfpontes/agent-dev-crew)** · **[Live demo](https://agent-dev-crew.vercel.app)**

<br>

### [Graph RAG Vault](https://github.com/leonfpontes/graph-rag-vault)

Turns a Markdown vault into a typed knowledge graph, with hybrid search and an answer that cites a note
on every sentence.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metric-rag-dark.png">
  <img src="assets/metric-rag-light.png" width="400" alt="91% vs 73%: expected notes in the top 5, hybrid and vectors only">
</picture>
</p>

Against vectors only, hybrid is +18 points, most of it on multi-hop questions (79% against 50%).

<a href="https://graph-rag-vault.vercel.app"><img src="assets/graph-rag-demo.gif" width="100%" alt="A question typed into the demo, the five results with the reason each one came in, the answer with a citation on every sentence, and the path it walked lighting up link by link."></a>

**[Code](https://github.com/leonfpontes/graph-rag-vault)** · **[Live demo](https://graph-rag-vault.vercel.app)**

## Stack

**AI** &nbsp;
![Claude API](https://img.shields.io/badge/Claude_API-14213D?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-14213D?style=flat-square)
![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG-14213D?style=flat-square)
![transformers.js](https://img.shields.io/badge/transformers.js-14213D?style=flat-square)
![Evals with LLM judges](https://img.shields.io/badge/Evals_with_LLM_judges-14213D?style=flat-square)

**Code** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-14213D?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-14213D?style=flat-square)
![React](https://img.shields.io/badge/React-14213D?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-14213D?style=flat-square)
![Python](https://img.shields.io/badge/Python-14213D?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-14213D?style=flat-square)

**Data and delivery** &nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14213D?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-14213D?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-14213D?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14213D?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-14213D?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-14213D?style=flat-square)

## Contact

[leopontes.com.br/ai](https://www.leopontes.com.br/ai) ·
[contato@leopontes.com.br](mailto:contato@leopontes.com.br) ·
[LinkedIn](https://www.linkedin.com/in/leonardo-fonseca-pontes-465740103/)
