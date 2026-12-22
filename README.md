### Hi, I'm Pranathi 👋

Backend engineer based in Hyderabad, India. I build **deterministic Python services**, **well-tested APIs**, and **citation-grounded retrieval tools**, and I contribute to open-source projects.

[![GitHub](https://img.shields.io/badge/GitHub-pallantipranathi--max-181717?logo=github)](https://github.com/pallantipranathi-max)
[![Email](https://img.shields.io/badge/Email-pallantipranathi%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:pallantipranathi@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-PROFILE)

---

### Currently building
* **[FlareGuard](https://github.com/pallantipranathi-max/flareguard)**: a deterministic verification service for satellite thermal hotspots. It attributes detections to industrial facility boundaries, checks 21-day persistence, applies five tagged rules, and answers protocol questions with page citations. Built with FastAPI, SQLAlchemy, Alembic, and PostgreSQL. It has 77 tests at about 93% coverage, and runs lint, format, security scans, and a Docker build in CI.

### Core stack
* **Backend:** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy, Alembic, PostgreSQL, SQLite
* **Security:** bcrypt password hashing, JWT with revocation, rate limiting, security headers, Content Security Policy
* **Data and geospatial:** Shapely, NumPy, DBSCAN clustering, GeoJSON
* **Retrieval:** hybrid BM25 and NumPy search with citation-grounded answers
* **Tooling:** pytest, Ruff, Bandit, pip-audit, Docker, GitHub Actions
* **Protocols:** Model Context Protocol (MCP) servers

### Open-source contributions
* **[lbedner/aegis-stack #2270](https://github.com/lbedner/aegis-stack/pull/2270)** *(merged)*: fixed `evals_rule` validation for installed AI services across the CLI, resolver, and Copier templates, with regression tests.
* **[cubrid-lab/cubrid-mcp-server #629](https://github.com/cubrid-lab/cubrid-mcp-server/pull/629)** *(merged)*: added offline JSON validation tests for fenced examples in the English and Korean `TOOLS` references.
* **[cubrid-lab/cubrid-mcp-server #631](https://github.com/cubrid-lab/cubrid-mcp-server/pull/631)** *(merged)*: added offline JSON validation for the README MCP client setup snippets.
* **[sunpy/sunpy #8976](https://github.com/sunpy/sunpy/pull/8976)** *(open)*: updates the deprecated `CTYPE2` header key (`'HPLT-TAN'`), with a regression test and a changelog entry.

### How I work
* Explicit rules over opaque heuristics where a decision needs to be explained.
* Tests and runtime checks before a change is called done.
* Documented limitations: I say what is not yet verified.

### Get in touch
Open to backend, AI-systems, and open-source roles. Reach me at [pallantipranathi@gmail.com](mailto:pallantipranathi@gmail.com) or through the links above.

