# Panagiotis Tsembekis

Computer Science at the University of Cyprus, graduating June 2027 · Nicosia, Cyprus

## About

I'm looking for a **graduate software engineering role in backend, platform or trading and fintech engineering**. I'm an EU citizen and open to relocating.

Most of my work so far is backend and distributed systems: a Go framework that certifies trading gateways at Talos, an exactly-once RPC layer, and fixes merged into Pydantic and Pyrefly. Right now I'm co-founding [Stekki](https://getstekki.com), a loyalty-card platform for local businesses in Cyprus, and writing my BSc thesis on routing LLM requests across edge and cloud deployments.

## Selected projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**rifl-go**](https://github.com/tsembp/rifl-go) | Exactly-once RPC layer over Go's `net/rpc`, so a retry after a lost reply never repeats its side effects. On bare-metal CloudLab, a standby took over in 2.1 to 3.7 ms (median) across 20+ SIGKILLs per configuration, with zero duplicate effects. | Go, bbolt |
| [**Entoli**](https://github.com/tsembp/testobugs-boc-7) | Safety gateway between AI agents and bank payments, built at Bank of Cyprus FinTech Hackathon 7.0 (**2nd place of 50 teams**). It checks payments an AI proposes, such as hidden text in invoices, mismatched fields and unusually large amounts, before the owner approves them at the bank. | Python, FastAPI, MCP, React |
| [**One-Stop Ride-Hail**](https://github.com/tsembp/one-stop-ride-hail) | Ride-hailing backend with the business logic in SQL Server (procedures, triggers, views) behind a thin Flask API. One route procedure generates about 2,200 alternative paths in about 400 ms. Course grade 9.5/10. | T-SQL, Flask, React, TypeScript |
| [**Stekki**](https://getstekki.com) | Digital loyalty cards for local businesses, with Apple and Google Wallet passes, live updates over APNs and consent-aware location notifications. Early access in Cyprus. | Go, PostgreSQL, Next.js |

## Open source

- **[Pydantic](https://github.com/pydantic/pydantic):** fixed `ImportString` so failures inside the imported module are no longer masked, with regression tests ([PR #12740](https://github.com/pydantic/pydantic/pull/12740), merged February 2026).
- **[Pyrefly](https://github.com/facebook/pyrefly) (Meta's Python type checker):** fixed `SelfType` attribute lookup for classes inheriting from `Any`, with regression tests ([PR #2271](https://github.com/facebook/pyrefly/pull/2271), merged January 2026).

## Experience

- **Talos**, Software Engineer Intern (Jun to Sep 2026): built a Go framework that certifies trading gateways. It now runs across 30+ of them.
- **Wargaming**, Junior Engineer Intern (Jul 2025 to Jan 2026): Python, FastAPI and Kubernetes tooling for the production support team.
- **CYENS Centre of Excellence**, Software Engineer Intern (Jun to Jul 2025): LangChain pipelines for an AI storytelling research platform.

## Tech

<p>
  <img src="assets/logos/go.png" height="40" alt="Go" title="Go"/>
  <img src="assets/logos/python.png" height="40" alt="Python" title="Python"/>
  <img src="assets/logos/java.png" height="40" alt="Java" title="Java"/>
  <img src="assets/logos/typescript.png" height="40" alt="TypeScript" title="TypeScript"/>
  <img src="assets/logos/postgresql.png" height="40" alt="PostgreSQL" title="PostgreSQL"/>
  <img src="assets/logos/kubernetes.png" height="40" alt="Kubernetes" title="Kubernetes"/>
  <img src="assets/logos/docker.png" height="40" alt="Docker" title="Docker"/>
  <img src="assets/logos/linux.png" height="40" alt="Linux" title="Linux"/>
</p>

Also: SQL, FastAPI, Spring Boot, Next.js, LangChain, MySQL, Git.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/panagiotis-tsembekis/) · [Portfolio](https://tsembp.github.io/)
