### Alexander Paleev

Senior Full Stack Engineer · AI Engineering. I build LLM features inside a product and measure whether they work: RAG, evals, MCP. 7+ years of React, TypeScript and Next.js. Valencia, Spain · remote.

**[CloudStorageApp-Ionic](https://github.com/Alexandr-Paleev/CloudStorageApp-Ionic)** is my open-source file-storage product, built and run solo, live at [cloud-storage-web-xi.vercel.app](https://cloud-storage-web-xi.vercel.app). It has an Ionic and React app, a Next.js site and Vercel functions in one Nx monorepo.

- **RAG with citations.** A question about your files is answered from their pieces, with numbered sources. It runs free for every account on Cloudflare Workers AI. ([decision record](https://github.com/Alexandr-Paleev/CloudStorageApp-Ionic/blob/main/docs/decisions/0019-questions-are-answered-from-pieces-of-the-files.md))
- **Evals in Python.** Search and answers are graded by rules in CI, in English, Spanish and Russian.
  - An English-only embedding model found 25% of cross-language queries, and bge-m3 found 97%, so bge-m3 runs the free path.
  - Two changes that looked like fixes were measured and rejected as within noise. ([evals](https://github.com/Alexandr-Paleev/CloudStorageApp-Ionic/tree/main/evals))
- **An MCP server for Claude Code.** OAuth 2.1 with a consent page, and three read-only tools. Testing a real client before launch showed that the assistant's token could change the user's password at Supabase Auth. A Custom Access Token hook closed it, and it was verified in production. ([decision record](https://github.com/Alexandr-Paleev/CloudStorageApp-Ionic/blob/main/docs/decisions/0020-agents-read-the-files-through-mcp.md))
- **The rest of the product.** Stripe billing, 2,200+ unit tests, Playwright, a strict CSP, mobile LCP from over 7 s to under 4 s, and 20 architecture decision records.

Also: [ionic-treeshake-repro](https://github.com/Alexandr-Paleev/ionic-treeshake-repro) is a reproduction of why Vite ships Ionic components an app never renders. It was reported upstream.

[LinkedIn](https://www.linkedin.com/in/alexander-paleev) · [Site](https://alexandr-paleev.github.io)
