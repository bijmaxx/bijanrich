# Bijan

**Senior Software Engineer - Platform Engineering, APIs & Developer Tooling**  
Rust · Python · Rails · TypeScript · PostgreSQL · APIs · Integrations · AI-assisted Development

I build developer-facing platforms and production software for complex, data-heavy systems: APIs, integrations, internal tools, orchestration workflows, dashboards, deployment automation, monitoring, and operational interfaces.

My strongest work is in systems that need to be easy to understand, debug, reproduce, and operate. I care about clear interfaces, fast feedback loops, reliable integrations, useful observability, and reducing the cognitive overhead of working with complex software.

I have worked across small teams, acquired-company integrations, hedge-fund infrastructure, SaaS platforms, and private financial systems, often owning the full path from architecture and data modeling through production deployment, monitoring, and operational support.

## Developer Platform & Tooling

Built developer-facing and operator-facing systems where the main product was not just the runtime, but the workflow around it: APIs, CLIs, dashboards, browser tools, automation workflows, AI tool interfaces, and operational review surfaces.

What this work demonstrates:

- API design, WebSocket command/control flows, authentication flows, and external service integration
- CLI and internal-tool design for local workflows, debugging, automation, and repeatable operations
- MCP-based interfaces and CLI tooling for AI-assisted interaction with internal services
- Judgment around choosing MCP, CLIs, dashboards, or scripts based on local vs. remote execution, debuggability, and operational complexity
- Developer experience work focused on fast feedback, reproducibility, clear interfaces, observability, and lower cognitive load

## APIs & Integrations

A major part of my recent work has been integrating with external systems that have different latency, reliability, authentication, and failure-mode characteristics.

Examples include:

- Broker APIs, execution APIs, prop-firm systems, and market-data providers
- WebSocket APIs for real-time state, commands, and monitoring
- Authentication flows, session handling, retries, error recovery, and state reconciliation
- Dashboards and review tools for making integration behavior visible and debuggable
- Browser automation infrastructure, proxy/session management, Docker workers, monitoring, and failure recovery

## Production Systems Example: Trading Infrastructure

Trading is the hardest recent production use case I worked in, but the domain is not the point. The engineering problem was building a platform where reliability, correctness, observability, integrations, and operator experience mattered.

### Multi-Account Operations Workstation

Built an internal execution and monitoring application for managing 11 funded-style trading accounts from one operator surface. The system combined frontend workflows, backend APIs, broker integrations, account state, copy-trading fan-out, risk controls, monitoring views, and operator-facing explanations.

What it demonstrates:

- End-to-end platform ownership across UI, APIs, runtime state, data models, and operational controls
- Real-time account monitoring with per-account position, balance, drawdown, and guardrail visibility
- Copy-trading and account fan-out workflows with risk limits, kill switches, flatten/cancel controls, and live dispatch review
- Replayable research and backtesting workflows for evaluating 1,000+ strategy/configuration variants
- Operator-focused UX for high-pressure systems where system state and action consequences need to be clear

![Trading fleet dashboard](./assets/trading-fleet-dashboard.png)

![Strategy explorer](./assets/strategy-explorer.png)

![Live execution dashboard](./assets/live-execution-dashboard.png)

![Mobile control surface](./assets/mobile-control-surface.png)

### Rust/Python Research & Execution Platform

Built Rust/Python infrastructure for ingestion, replay, simulation, strategy evaluation, evidence capture, and runtime workflows. The goal was to make experiments reproducible, inspectable, and comparable across live, historical, and simulated data.

What it demonstrates:

- Platform architecture for long-running research and execution systems
- Shared runtime semantics between simulation, paper trading, and live evaluation
- High-speed backtesting, sortable result analysis, and configuration comparison workflows
- Data pipelines, event storage, replay tooling, experiment metadata, and evidence capture
- Developer experience work around debugging, reproducibility, and operational visibility

### Data & Analytics Infrastructure

Built ingestion, normalization, storage, query, and analysis workflows using PostgreSQL, ClickHouse, SQLite, Python, SQL, and event-based data models.

What it demonstrates:

- Database schema design, indexing, migrations, and query optimization
- Event logs, replayable workflows, analytics pipelines, and metrics
- High-volume strategy evaluation and SQL-native backtesting
- Practical data systems for decision support, monitoring, and operational review

## Professional Background

- Built automated trading, research, analytics, and operations infrastructure for a hedge fund, including backtesting pipelines, strategy evaluation, dashboards, monitoring, and cloud operations.
- Led post-acquisition integration work at FocusVision across five acquired SaaS systems, coordinating engineers and sysadmin teams through data migrations, infrastructure changes, production releases, and customer-impacting fixes.
- Owned end-to-end software delivery at 24tru in a two-developer team, including Rails features, APIs, data migrations, deployments, maintenance, search infrastructure, and production support.
- Improved Solr/search indexing performance by roughly 100x by replacing a slow indexing workflow with a custom Java pipeline.

## Public Engineering Work

- [Aikido Systematic Trading](https://github.com/bijmaxx/aikido-systematic-trading) - Rust-first research and execution platform combining simulation, runtime systems, data pipelines, and operational tooling for systematic workflows.
- [Polymarket Trader Intelligence](https://github.com/bijmaxx/polymarket-trader-intelligence) - CLI toolkit for wallet alerts, replayable market analysis, SQLite storage, and trader profile intelligence.
- [Vector Backtester](https://github.com/bijmaxx/vector-backtester) - ClickHouse-backed analytics and backtesting engine using SQL-native vectorized execution.
- [Matching System](https://github.com/bijmaxx/matching-system) - Explainable event-matching system for cross-platform market analysis and data normalization.
- [Polymarket Weather Research](https://github.com/bijmaxx/polymarket-weather-research) - Research engine with market ingestion, signal evaluation, experiment tracking, and paper-trading workflows.
- [Polymarket Oracle Bot](https://github.com/bijmaxx/polymarket-oracle-bot) - Research prototype for studying oracle timing, market behavior, and automation workflows.

## Core Engineering Areas

- Platform engineering, API design, integrations, service design, and production debugging
- Developer tooling, CLIs, internal tools, browser automation, AI-assisted workflows, and operational interfaces
- Rails/PostgreSQL SaaS development, database design, migrations, indexing, and query optimization
- Python/Rust systems engineering for data-heavy workflows, simulation, runtime logic, and automation
- TypeScript/React dashboards, admin tools, browser extensions, and operator workflows
- Docker, Kubernetes, AWS, Linux, Ansible, CI/CD, deployment automation, monitoring, Grafana, and production operations

## Stack

**Languages:** Ruby, Python, Rust, TypeScript, Go, SQL  
**Backend:** Rails, FastAPI, APIs, WebSockets, background jobs, CLI systems  
**Frontend:** React, TypeScript, HTML, CSS, dashboards, admin tools, browser extensions  
**Data:** PostgreSQL, ClickHouse, SQLite, ETL, event logs, analytics pipelines  
**Infrastructure:** AWS, Docker, Kubernetes, Linux, Ansible, CI/CD, Grafana, Prometheus  
**Tooling:** MCP servers/tools, Codex/Claude-style coding agents, CLIs, browser automation, internal platforms  
**Domains:** SaaS, internal tools, automation, analytics, research infrastructure, trading systems, data-heavy products
