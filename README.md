## Leonardo Pontes · AI Engineer

I build AI agents that do real work, and I measure them: LLM agents connected to tools through the
Model Context Protocol (MCP), retrieval over company knowledge, and evaluations that show what actually
works. Before AI engineering I worked as a product owner and PMO lead, and I founded GiraHub, a
multi-tenant SaaS in production. Remote, from Ribeirão Preto, Brazil (UTC-3).

### Projects

Each repository publishes its evaluation in the README, with a live demo.

- **[Atlas · Design System MCP Server](https://github.com/leonfpontes/atlas-ds-mcp)** gives coding
  agents the tokens, components and usage rules of a design system, and checks the screens they write.
  Valid screens: 23.3% without Atlas, 98.3% with the lookups alone, 100% with the full server.
  [Demo](https://atlas-ds-mcp.vercel.app)
- **[Agent Dev Crew](https://github.com/leonfpontes/agent-dev-crew)** runs a crew of agents (PO,
  Engineer, Reviewer, QA) from a feature request to a tested diff, with a human approval gate and the
  cost of every step. Measured against one agent, the single agent won: it passed 100% of requests
  against 88%, at about half the cost. [Demo](https://agent-dev-crew.vercel.app)
- **[Graph RAG Vault](https://github.com/leonfpontes/graph-rag-vault)** turns a Markdown vault into a
  typed knowledge graph, with hybrid search and an answer that cites a note on every sentence. Expected
  notes in the top 5: 91% hybrid, 73% vectors only. [Demo](https://graph-rag-vault.vercel.app)

### Stack

- **AI:** Claude API, MCP, RAG with hybrid search, embeddings in the browser (transformers.js),
  evaluation harnesses with LLM judges
- **Code:** TypeScript, Node.js, React, Vite, Tailwind CSS, shadcn/ui, Python, FastAPI, Next.js
- **Data and delivery:** PostgreSQL, SQLite, Docker, GitHub Actions, Vercel, Vitest, Playwright

### Contact

[leopontes.com.br/ai](https://www.leopontes.com.br/ai) ·
[contato@leopontes.com.br](mailto:contato@leopontes.com.br) ·
[LinkedIn](https://www.linkedin.com/in/leonardo-fonseca-pontes-465740103/)
