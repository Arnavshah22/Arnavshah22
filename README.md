<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:7c3aed&fontColor=ffffff&height=160&section=header&text=Arnav%20Shah&fontSize=48&fontAlignY=35&desc=AI%20Engineer%20%C2%B7%20LLM%20agents%2C%20MCP%2C%20evals&descAlignY=58&descSize=18" alt="Arnav Shah, AI Engineer" width="100%" />
</p>

AI engineer who builds LLM agents that are safe to run unattended: tools the model can't misuse, findings a deterministic check replays before anyone acts on them, and evals that catch regressions. Python and TypeScript. Vadodara, India.

## Now

**Agent Engineer, CBBytes** · Jul 2026 to present

- Built an autonomous QA agent (TypeScript, Playwright) that caught 9/9 planted storefront bugs with 0 false positives, then re-architected it in Python so every AI-reported bug is replay-verified by a deterministic checker before it can fail a run (691 tests).
- Designed two provisioning agents on the Claude Agent SDK: a Domain Agent that sets DNS and SSL through the Cloudflare MCP server behind an operator purchase gate, and a Database Agent limited to 4 fixed MCP tools, with dry-run mode, retries and a per-call audit log.

## Before

- **Software Engineer Intern, CardTree Technologies (thedouble.ai)** · Dec 2025 to Jun 2026. Python/FastAPI RAG service with LLM entity and relation extraction and PageRank ranking; a Redis-queued DAG workflow engine connecting Salesforce, Gmail, Calendar, Calendly and Slack; a Next.js app serving about 800 users on AWS EC2.
- **Full-Stack Engineer Intern, Encubatorr (TranQuility Inc.)** · Jul to Oct 2026. LLM drafting workflow with human approval gates that published 100+ posts; CorpNet LLC-filing integration for about 2.6K users.
- **Lead Engineer, Web, Ananta'25 (GSFC University)** · Led four engineers on the fest platform: 10,000+ registrations with zero downtime.

## Selected projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [hearth](https://github.com/Arnavshah22/hearth) | Voice-first MCP server for family caregiving, built for the Alexa+ Hackathon. Risky writes need server-enforced confirmation. 24/24 tool routing and 51 ms p95 tool latency on its golden eval. | TypeScript, MCP, SQLite, Docker |
| [rag-eval-deepeval](https://github.com/Arnavshah22/rag-eval-deepeval) | RAG app plus a layered DeepEval suite (~88 metrics) and a baseline-vs-candidate regression harness that returns PASS, REVIEW or FAIL. Tolerances set from a measured noise floor. | Python, DeepEval, Chroma |
| [indstocks-mcp](https://github.com/Arnavshah22/indstocks-mcp) | Read-only MCP server over the official INDstocks API, published on npm. Ships no order-placement tools, by design. | TypeScript, MCP |
| [coldreach](https://github.com/Arnavshah22/coldreach) | Job-outreach pipeline that refuses to send an email whose per-company paragraph you haven't written. 25/day cap, Hunter verification. | Python |
| [Spur-AI-live-chat-agent](https://github.com/Arnavshah22/Spur-AI-live-chat-agent) | Support chat agent with SSE streaming, Postgres persistence, a Redis cache that degrades gracefully, and retries with backoff. | TypeScript, Express, React, Prisma |
| [Dual-Image-Super-Resolution](https://github.com/Arnavshah22/Dual-Image-Super-Resolution-for-optical-Satellite-Imagery) | Two-frame EDSR-style super-resolution for Proba-V satellite imagery. v2 rebuilt the data pipeline: 16-bit data, native x3 scale, cloud masks. | PyTorch |

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,nodejs,fastapi,nextjs,react,postgres,mysql,mongodb,redis,sqlite,docker,aws,cloudflare&perline=7" alt="Python, TypeScript, Node.js, FastAPI, Next.js, React, PostgreSQL, MySQL, MongoDB, Redis, SQLite, Docker, AWS, Cloudflare" />
</p>

Python, TypeScript, Node.js, FastAPI, Next.js, React · PostgreSQL, MySQL, MongoDB, Redis, SQLite, Qdrant · Claude Agent SDK, MCP, CrewAI, LangGraph, Playwright, DeepEval · AWS EC2/S3, Docker, Cloudflare

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Arnavshah22&show_icons=true&hide_border=true&hide_rank=true&hide=stars,issues,contribs&custom_title=GitHub%20activity" alt="GitHub activity" />
</p>

## Contact

[LinkedIn](https://www.linkedin.com/in/arnavshah-222004s/) · arnavshaw2015@gmail.com
