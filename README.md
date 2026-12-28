# Awesome AI Coding & Dev Tooling [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, opinionated list of the tools that actually earn a place in a working developer's setup — coding agents, terminal quality-of-life, testing, docs, infrastructure, and the learning resources worth bookmarking.

Almost everything here is free or open source; where a tool is closed source, paid-only, or has a paid tier, the note says so. No affiliate links, and nothing kept around for padding — every entry has to do a job the alternatives on the same page don't.

**Last reviewed:** November 2026 · 206 entries

---

## Contents

- [Start here](#start-here)
- [AI coding agents](#ai-coding-agents)
- [AI editors & IDE extensions](#ai-editors--ide-extensions)
- [Agent frameworks & SDKs](#agent-frameworks--sdks)
- [Local models & inference](#local-models--inference)
- [MCP & agent tooling](#mcp--agent-tooling)
- [Prompting, context & cookbooks](#prompting-context--cookbooks)
- [Evals, benchmarks & LLM observability](#evals-benchmarks--llm-observability)
- [Terminal & shell quality of life](#terminal--shell-quality-of-life)
- [Git, CI & release automation](#git-ci--release-automation)
- [Testing & code quality](#testing--code-quality)
- [Editors, terminals & fonts](#editors-terminals--fonts)
- [Docs, diagrams & knowledge](#docs-diagrams--knowledge)
- [Backend, infra & self-hosting](#backend-infra--self-hosting)
- [APIs, testing tools & data](#apis-testing-tools--data)
- [Learning & interview prep](#learning--interview-prep)
- [Awesome lists & discovery](#awesome-lists--discovery)
- [Free stuff for developers](#free-stuff-for-developers)

---

<!-- Freebuff appears here and again as the first entry of AI coding agents on purpose. -->
<!--lint disable double-link-->

## Start here

If you read nothing else, start with these. They cover the widest range of work for the least setup.

- [Freebuff](https://github.com/CodebuffAI/freebuff) - The free coding agent. Runs in your terminal (`npm install -g freebuff`), as a desktop app, in the browser, and against any GitHub repo. Ships 9 specialized subagents — a code reviewer that checks its own edits, a file picker, browser use — instead of asking one model to do everything. Free is literal: no card, no API key, no config, funded by labelled ads, with usage metered as an hours-per-day allowance (region-dependent) and unlimited messages inside each hour-long session. Two commands from install to a working agent loop, which is why it's first here.
- [ripgrep](https://github.com/BurntSushi/ripgrep) - The search tool everything else is measured against. Recursively greps a repo in milliseconds, respects `.gitignore` by default. Once you have it, `grep -r` feels broken.
- [fzf](https://github.com/junegunn/fzf) - Fuzzy finder that plugs into anything: file open, command history, Git branches, `kill` targets. Two lines of shell config changes how you use a terminal forever.
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x) - Step-by-step guides to rebuilding the tools you use daily (Git, a database, a shell, a regex engine). The fastest way to stop being mystified by your stack.

---

## AI coding agents

Tools that take a task in natural language and edit a real repository.

<!-- Freebuff is featured above and leads this section on purpose. -->
<!--lint disable double-link-->
- [Freebuff](https://github.com/CodebuffAI/freebuff) - Ad-funded agent for terminal, desktop, web and GitHub repos. Multi-agent architecture with a built-in reviewer pass; the free tier is a daily hours allowance, with no card or API key.
- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's terminal agent. Strong at multi-file refactors and long-horizon work; the repo hosts docs, issues and release notes (the tool itself is closed source).
- [Codex CLI](https://github.com/openai/codex) - OpenAI's open-source terminal agent. Sandboxed execution by default, good non-interactive/CI story.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source agent with a generous free tier and a large context window.
- [OpenCode](https://github.com/sst/opencode) - Provider-agnostic terminal agent with a polished TUI and a client/server split you can script against.
- [Crush](https://github.com/charmbracelet/crush) - Charm's agent, built for beautiful terminals and multi-model flexibility.
- [Aider](https://github.com/Aider-AI/aider) - The Git-native pair programmer. Every change becomes a commit with a sensible message, which makes its work trivially reviewable and revertable.
- [Cline](https://github.com/cline/cline) - VS Code agent with explicit plan/act modes and per-step approval. Great when you want to watch every edit land.
- [Roo Code](https://github.com/RooCodeInc/Roo-Code) - Cline fork with custom modes, orchestration and broader model support.
- [Goose](https://github.com/block/goose) - Block's local, extensible agent. Everything is an MCP extension, so it composes with your existing tooling.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) - Formerly OpenDevin. Full agent platform you can self-host, with a browser sandbox for real end-to-end tasks.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Desktop AI workspace that keeps project notes and acceptance criteria with repository work, then delivers code changes and verification through ProductDeveloper.
- [Seele for Desktop](https://www.seeles.ai/download) - Edit gameplay scripts and game assets together in local Unity, Unreal Engine and Godot projects with an AI agent.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Research-grade agent that turns issues into patches; the reference implementation behind a lot of SWE-bench work.
- [Continue](https://github.com/continuedev/continue) - Open-source IDE assistant with custom autocomplete, chat and agent modes, wired to any model you like.
- [Tabby](https://github.com/TabbyML/tabby) - Self-hosted, GPU-friendly coding assistant. The answer when code can't leave your network.
- [Amazon Q Developer CLI](https://github.com/aws/amazon-q-developer-cli) - AWS's terminal agent, with inline shell autocomplete and AWS-aware context.
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Gemini CLI fork tuned for Qwen models; a solid free path to strong local-model agent performance.
- [Plandex](https://github.com/plandex-ai/plandex) - Built for large, multi-file changes that need to be planned and reviewed rather than fired off.
- [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) - Natural language into local code execution across Python, JS and shell, with your approval before anything runs.
- [gpt-engineer](https://github.com/gpt-engineer-org/gpt-engineer) - Specify an app in plain English, get a codebase. Still the clearest illustration of the spec-to-repo loop, though general agents now do the same job with more context.
- [Copilot CLI](https://github.com/github/copilot-cli) - GitHub's terminal agent; the natural pick if your org already standardizes on Copilot.
- [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) - Kanban board for orchestrating several coding agents at once, each in its own worktree.
- [ProPR](https://github.com/integry/propr) - Runs coding agents in parallel with a separate Docker container and Git worktree per task and turns labeled GitHub issues into reviewable pull requests.
- [Claude Code Router](https://github.com/musistudio/claude-code-router) - Point Claude Code at other providers, with per-task model routing and cost control.

<!--lint enable double-link-->

---

## AI editors & IDE extensions

- [Zed](https://github.com/zed-industries/zed) - GPU-rendered editor in Rust. Fast enough to feel different, with a native agent panel and real-time collaborative editing.
- [VS Code](https://github.com/microsoft/vscode) - Still the default, and the extension host every other tool integrates with. Copilot ships built in.
- [Void](https://github.com/voideditor/void) - Open-source Cursor alternative: bring your own API keys, agent mode included.
- [Twinny](https://github.com/twinnydotdev/twinny) - Fully offline, Ollama-backed autocomplete and chat inside VS Code and JetBrains.

---

## Agent frameworks & SDKs

- [Vercel AI SDK](https://github.com/vercel/ai) - The most ergonomic way to stream and tool-call across providers in TypeScript/React.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, graph-based agents with durable execution and human-in-the-loop checkpoints. Best choice when an agent needs to survive failures.
- [LangChain](https://github.com/langchain-ai/langchain) - Broad integration library. Useful glue even if you skip the abstractions.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Retrieval-first framework: chunking, indexes, query engines, agentic RAG.
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's multi-agent conversation framework, with strong code-execution support.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based crews of agents; the mental model clicks fast for business workflows.
- [Agno](https://github.com/agno-agi/agno) - Lightweight, performance-focused agents with memory and multimodal tools.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) - Type-safe agents with validation built in. The Python analogue of a good TS SDK.
- [Smolagents](https://github.com/huggingface/smolagents) - Hugging Face's minimal code-writing agents; tiny API surface, easy to read end to end.
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript agent/workflow framework with evals, memory and local dev UI.
- [OpenAI Swarm](https://github.com/openai/swarm) - Deliberately minimal, handoff-based orchestration. Educational: good for understanding agents-as-routines, not for production.
- [LiteLLM](https://github.com/BerriAI/litellm) - One OpenAI-compatible API in front of ~100 providers, with budgets, routing and fallbacks. Saves you from provider lock-in.
- [Portkey Gateway](https://github.com/Portkey-AI/gateway) - Self-hostable AI gateway: retries, caching, guardrails, observability in one hop.
- [Instructor](https://github.com/567-labs/instructor) - Structured, validated outputs out of LLMs with automatic retries on schema failures.
- [Outlines](https://github.com/dottxt-ai/outlines) - Constrained generation so the model *cannot* emit invalid JSON/regex/grammar.
- [DSPy](https://github.com/stanfordnlp/dspy) - Program, don't prompt: optimize prompts and pipelines against a metric instead of hand-tuning.

---

## Local models & inference

- [Ollama](https://github.com/ollama/ollama) - One command to run a model locally with an OpenAI-compatible API. The right starting point.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - The C/C++ inference engine under half the ecosystem. Runs everywhere, quantizes aggressively.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput GPU serving with PagedAttention. The default for self-hosted production.
- [SGLang](https://github.com/sgl-project/sglang) - Fast structured-generation and prefix-caching runtime; excellent for agent workloads with shared prompts.
- [Transformers](https://github.com/huggingface/transformers) - The reference library for models, tokenizers and fine-tuning.
- [text-generation-webui](https://github.com/oobabooga/text-generation-webui) - Batteries-included local UI with every sampler and loader you'd want to experiment with.
- [MLC LLM](https://github.com/mlc-ai/mlc-llm) - Compiles models for phones, browsers and unusual hardware.
- [exo](https://github.com/exo-explore/exo) - Pool your own devices into one inference cluster.

---

## MCP & agent tooling

- [MCP Servers](https://github.com/modelcontextprotocol/servers) - The official reference servers (filesystem, memory, fetch and friends). Read one before writing your own.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Build MCP servers and clients in TypeScript in a few dozen lines.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - The same for Python.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Debug tool calls and schemas interactively instead of guessing.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Official GitHub tools: issues, PRs, code search, Actions.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Give agents a real browser with accessibility-tree snapshots instead of screenshots.
- [Seele MCP](https://www.seeles.ai/mcp) - Lets a coding agent create a game build and tune the same project after a playtest.
- [Browser Use](https://github.com/browser-use/browser-use) - Make any site scriptable by an agent; the most practical browser-automation layer today.
- [Stagehand](https://github.com/browserbase/stagehand) - Hybrid approach: deterministic Playwright where you can be, LLM steps where you can't.
- [Firecrawl](https://github.com/mendableai/firecrawl) - Turn any site into clean LLM-ready markdown, with crawling and structured extraction.
- [OpenTUI](https://github.com/CodebuffAI/opentui) - TypeScript library for building terminal UIs; the renderer under several agent CLIs.
- [Memory Cloud](https://github.com/DomiAi2026/memory-cloud) - MCP server that shares one cloud memory across Claude Code, Codex, Cursor and other Agents, across computers and sessions.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Open-source (Apache-2.0) MCP hub and local SQLite Desktop mini-server connecting Claude Code, Codex, Gemini, Cursor, OpenClaw, and Hermes in shared coordination rooms with cross-agent mention wakes and proposal voting (hosted network has free and paid tiers).

---

## Prompting, context & cookbooks

- [Awesome Copilot](https://github.com/github/awesome-copilot) - Real-world instruction files, chat modes and prompt sets maintained by GitHub.
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) - The most complete academic-meets-practical reference on prompting techniques.
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts) - The classic prompt collection; still the fastest way to get unstuck on a task shape.
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) - 21 lessons from prompt basics through RAG, agents and fine-tuning.
- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Companion course focused specifically on agent design patterns.
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - Working RAG and agent applications you can clone and adapt, not just links.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) - Copy-paste recipes for function calling, embeddings, streaming and structured outputs.
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) - Tool use, prompt caching, sub-agents and evaluation patterns, with runnable notebooks.

---

## Evals, benchmarks & LLM observability

- [Promptfoo](https://github.com/promptfoo/promptfoo) - Declarative evals, red-teaming and CI regression gates for prompts. The highest-leverage tool in this section.
- [Langfuse](https://github.com/langfuse/langfuse) - Self-hostable tracing, prompt management and cost analytics for LLM apps.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - OpenTelemetry-native tracing and eval UI that works locally with one command.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style unit tests for LLM outputs: hallucination, relevancy, toxicity.
- [Ragas](https://github.com/explodinggradients/ragas) - Metrics built specifically for RAG quality (faithfulness, context precision).
- [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - The standard harness for academic benchmarks across hundreds of models.
- [OpenAI Evals](https://github.com/openai/evals) - Framework plus a public registry of eval suites.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Real GitHub issues, real test suites. The benchmark that made agent claims comparable.
- [codebuff-swe-bench](https://github.com/CodebuffAI/codebuff-swe-bench) - Open harness used to benchmark Codebuff/Freebuff against SWE-bench; reusable for your own agent.
- [evalbuff](https://github.com/CodebuffAI/evalbuff) - Eval tooling from the same team for scoring agent runs.

---

## Terminal & shell quality of life

The two tools worth installing before anything else here — ripgrep and fzf — are in Start here, above.

- [fd](https://github.com/sharkdp/fd) - Friendlier `find`: sane defaults and readable syntax.
- [bat](https://github.com/sharkdp/bat) - Drop-in `cat` replacement with syntax highlighting, Git markers and line numbers.
- [eza](https://github.com/eza-community/eza) - Modern `ls`: icons, Git status, tree mode, human-readable sizes.
- [zoxide](https://github.com/ajeetdsouza/zoxide) - Smarter `cd` that learns where you actually go — `z proj` in, right directory out.
- [starship](https://github.com/starship/starship) - Fast, cross-shell prompt that shows exactly the context you need.
- [atuin](https://github.com/atuinsh/atuin) - Searchable, syncable shell history in SQLite. `Ctrl+R` upgraded permanently.
- [tmux](https://github.com/tmux/tmux) - Terminal multiplexer; keep long agent runs alive across disconnects.
- [zellij](https://github.com/zellij-org/zellij) - Friendlier multiplexer with layouts, panes and a built-in status bar.
- [direnv](https://github.com/direnv/direnv) - Per-directory env vars, loaded automatically. Ends "works on my machine" env drift.
- [mise](https://github.com/jdx/mise) - One tool for language versions, env vars and task running.
- [just](https://github.com/casey/just) - A command runner that reads like a Makefile you'd actually want to maintain.
- [watchexec](https://github.com/watchexec/watchexec) - Re-run a command when files change; no watcher boilerplate.
- [hyperfine](https://github.com/sharkdp/hyperfine) - Benchmark shell commands with warmups and statistical output. Stop guessing at performance.
- [dust](https://github.com/bootandy/dust) - Intuitive disk-usage tree that answers "what is eating my disk".
- [duf](https://github.com/muesli/duf) - Readable `df`: a colored table of mounted filesystems and their free space.
- [btop](https://github.com/aristocratos/btop) - Replacement for `top` with per-core CPU, memory, disk and network graphs, on Linux, macOS and Windows.
- [glow](https://github.com/charmbracelet/glow) - Read Markdown in the terminal, including your README.
- [gum](https://github.com/charmbracelet/gum) - Shell-script UI toolkit: prompts, spinners, filters, styled output.
- [yazi](https://github.com/sxyazi/yazi) - Blazing-fast terminal file manager with previews.
- [VisiData](https://github.com/saulpw/visidata) - Explore CSVs, JSON and SQL results interactively in the terminal.
- [jq](https://github.com/jqlang/jq) - The JSON processor; worth learning properly once.
- [yq](https://github.com/mikefarah/yq) - Same idea for YAML/XML/TOML — essential for Kubernetes and CI files.
- [xh](https://github.com/ducaale/xh) - HTTP client with HTTPie's readable request syntax, rewritten in Rust for speed.
- [mkcert](https://github.com/FiloSottile/mkcert) - Locally-trusted TLS certs in one command. Kills HTTPS warnings in dev.
- [Nushell](https://github.com/nushell/nushell) - A shell where everything is structured data; pipes become queries.
- [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) - Plugin and theme framework for zsh; the config most zsh setups start from, for better and worse.

---

## Git, CI & release automation

lazygit, the terminal Git UI most people should learn first, is in Start here, above.

- [lazygit](https://github.com/jesseduffield/lazygit) - Terminal Git UI. Hunk staging and interactive rebase without memorizing flags.
- [GitHub CLI](https://github.com/cli/cli) - The `gh` CLI for PRs, issues, Actions and API calls from the shell — and for letting agents do the same.
- [delta](https://github.com/dandavison/delta) - Syntax-highlighted, side-by-side diffs. Makes code review in the terminal viable.
- [difftastic](https://github.com/Wilfred/difftastic) - Structural diffs that understand syntax, so moved code isn't a wall of red.
- [tig](https://github.com/jonas/tig) - Text-mode Git repository browser; unbeatable for archaeology.
- [gitui](https://github.com/extrawurst/gitui) - Fast Rust Git TUI, good on huge repos.
- [act](https://github.com/nektos/act) - Run GitHub Actions locally. Cuts the push-wait-fail loop to seconds.
- [pre-commit](https://github.com/pre-commit/pre-commit) - Manage Git hooks declaratively so lint/format checks never get skipped.
- [git-cliff](https://github.com/orhun/git-cliff) - Generate changelogs from conventional commits; highly templatable.
- [release-please](https://github.com/googleapis/release-please) - Automates version bumps, changelogs and release PRs from commit history.
- [semantic-release](https://github.com/semantic-release/semantic-release) - Fully automated publishing driven entirely by commit messages.
- [commitlint](https://github.com/conventional-changelog/commitlint) - Enforce commit message conventions in CI.
- [git-filter-repo](https://github.com/newren/git-filter-repo) - The correct way to rewrite history, purge secrets or split a monorepo.

---

## Testing & code quality

- [Vitest](https://github.com/vitest-dev/vitest) - Vite-native test runner: fast, watch-mode-first, Jest-compatible API.
- [Playwright](https://github.com/microsoft/playwright) - Cross-browser end-to-end testing with auto-waiting, tracing and codegen.
- [pytest](https://github.com/pytest-dev/pytest) - Python's testing standard: fixtures, parametrization, a plugin for everything.
- [Ruff](https://github.com/astral-sh/ruff) - Linter and formatter that replaces a dozen Python tools and runs in milliseconds.
- [Biome](https://github.com/biomejs/biome) - One fast Rust tool for JS/TS formatting and linting; a Prettier+ESLint replacement.
- [ESLint](https://github.com/eslint/eslint) - The configurable JS/TS linter; still the ecosystem's rule source of truth.
- [Prettier](https://github.com/prettier/prettier) - Opinionated formatting so style never appears in a diff again.
- [Semgrep](https://github.com/semgrep/semgrep) - Pattern-based static analysis you can write in minutes; great for enforcing team rules.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Detect committed secrets in history before they leak.
- [Trivy](https://github.com/aquasecurity/trivy) - Scan containers, filesystems, IaC and dependencies for vulnerabilities.
- [k6](https://github.com/grafana/k6) - Load testing as code, in JavaScript, with CI-friendly thresholds.
- [Knip](https://github.com/webpro/knip) - Finds unused files, exports and dependencies in JS/TS projects. Perfect pre-agent cleanup.
- [Hypothesis](https://github.com/HypothesisWorks/hypothesis) - Property-based testing for Python; finds the inputs you'd never write.
- [Testcontainers](https://github.com/testcontainers/testcontainers-java) - Real databases and services in Docker for integration tests; bindings for most languages.

---

## Editors, terminals & fonts

- [Neovim](https://github.com/neovim/neovim) - Modern Vim with Lua config and built-in LSP; the base most terminal AI plugins target.
- [Helix](https://github.com/helix-editor/helix) - Modal editor with sane defaults and multi-cursor editing; zero config to be productive.
- [WezTerm](https://github.com/wez/wezterm) - GPU terminal emulator configured in Lua, with multiplexing built in.
- [Ghostty](https://github.com/ghostty-org/ghostty) - Fast, native terminal with platform-correct behavior out of the box.
- [Alacritty](https://github.com/alacritty/alacritty) - Minimal GPU-accelerated terminal; configure and go.
- [Kitty](https://github.com/kovidgoyal/kitty) - Feature-rich GPU terminal with images, ligatures and layouts.
- [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) - Patched fonts with the glyphs that make your prompt and file icons render.
- [LazyVim](https://github.com/LazyVim/LazyVim) - Neovim distribution that's fast and easy to extend without a config project.
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) - Fuzzy picker for Neovim: files, grep, LSP symbols, git.
- [lazy.nvim](https://github.com/folke/lazy.nvim) - The plugin manager modern Neovim configs are built on.

---

## Docs, diagrams & knowledge

- [Docusaurus](https://github.com/facebook/docusaurus) - Docs site with versioning, i18n and MDX; the safest default for product docs.
- [MkDocs Material](https://github.com/squidfunk/mkdocs-material) - Markdown docs with search, annotations and a polished theme.
- [Starlight](https://github.com/withastro/starlight) - Astro-based docs framework with search, i18n and an accessible theme built in.
- [VitePress](https://github.com/vuejs/vitepress) - Minimal, extremely fast docs generator from Markdown, with a built-in search index.
- [Excalidraw](https://github.com/excalidraw/excalidraw) - Hand-drawn-style diagrams that are fast to make and pleasant to read.
- [tldraw](https://github.com/tldraw/tldraw) - Embeddable canvas/infinite-whiteboard toolkit, not just an app.
- [Mermaid](https://github.com/mermaid-js/mermaid) - Diagrams as text in Markdown; version-controllable and reviewable.
- [draw.io](https://github.com/jgraph/drawio) - Full-featured diagramming that stays usable offline.

---

## Backend, infra & self-hosting

- [Supabase](https://github.com/supabase/supabase) - PostgreSQL with auth, storage, realtime and row-level security; the fastest credible backend.
- [PocketBase](https://github.com/pocketbase/pocketbase) - Single-binary backend: SQLite, auth, file storage and an admin UI.
- [Appwrite](https://github.com/appwrite/appwrite) - Self-hosted backend with auth, databases, storage, functions and messaging.
- [Coolify](https://github.com/coollabsio/coolify) - Self-hosted Heroku/Vercel alternative with Git deploys and databases.
- [Dokploy](https://github.com/Dokploy/dokploy) - Lightweight PaaS on your own VPS; Docker + Traefik under the hood.
- [Traefik](https://github.com/traefik/traefik) - Reverse proxy that discovers services and handles certificates automatically.
- [Caddy](https://github.com/caddyserver/caddy) - Web server with automatic HTTPS and a config file you can read.
- [Grafana](https://github.com/grafana/grafana) - Dashboards over any data source; the default for metrics visualization.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - Self-hosted uptime monitoring with a genuinely nice UI and alerting.
- [Sentry](https://github.com/getsentry/sentry) - Error tracking with stack traces, releases and performance traces. Self-hostable.
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) - Vendor-neutral telemetry pipeline; instrument once, export anywhere.
- [MinIO](https://github.com/minio/minio) - S3-compatible object storage you can run locally or on-prem.
- [Docker Compose](https://github.com/docker/compose) - Declarative multi-container local environments.
- [Kubernetes](https://github.com/kubernetes/kubernetes) - The container orchestrator; learn it even if you never run a cluster alone.
- [k9s](https://github.com/derailed/k9s) - Terminal UI for Kubernetes that makes `kubectl` bearable.
- [lazydocker](https://github.com/jesseduffield/lazydocker) - TUI for containers, images, volumes and logs.
- [Awesome Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - The index of self-hostable software; enormous and well maintained.

---

## APIs, testing tools & data

- [Hoppscotch](https://github.com/hoppscotch/hoppscotch) - Lightweight, open-source API client that runs in the browser.
- [Bruno](https://github.com/usebruno/bruno) - Offline-first API client whose collections are plain files — diffable and committable.
- [DBeaver](https://github.com/dbeaver/dbeaver) - Universal database GUI for essentially every SQL engine.
- [Public APIs](https://github.com/public-apis/public-apis) - Huge, categorized index of free APIs for side projects and demos.
- [Mockoon](https://github.com/mockoon/mockoon) - Spin up mock APIs locally with no code; great for frontend work and agent sandboxes.
- [JSON Crack](https://github.com/AykutSarac/jsoncrack.com) - Visualize JSON/YAML as an interactive graph.

---

## Learning & interview prep

Build Your Own X, the highest-leverage item in this section, is in Start here, above.

- [Developer Roadmaps](https://github.com/kamranahmedse/developer-roadmap) - Visual paths for every role and technology; the best "what do I learn next" answer.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - System design fundamentals with diagrams and worked examples.
- [System Design 101](https://github.com/ByteByteGoHq/system-design-101) - Visual explanations of the concepts interviewers actually probe.
- [Coding Interview University](https://github.com/jwasham/coding-interview-university) - A complete, famously long CS study plan.
- [OSSU Computer Science](https://github.com/ossu/computer-science) - A free, accredited-quality CS curriculum assembled from open courses.
- [Project Based Learning](https://github.com/practical-tutorials/project-based-learning) - Tutorials that end with a working program, organized by language.
- [Every Programmer Should Know](https://github.com/mtdvio/every-programmer-should-know) - Short list of concepts with high career leverage.
- [Tech Interview Handbook](https://github.com/yangshun/tech-interview-handbook) - Practical prep: resumes, behavioral rounds, algorithms.
- [Awesome Interview Questions](https://github.com/DopplerHQ/awesome-interview-questions) - Questions grouped by language and stack.
- [The Algorithms](https://github.com/TheAlgorithms/Python) - Reference implementations of classic algorithms in readable Python.
- [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) - The open curriculum and codebase behind the platform.
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS) - Deep, free book series on JavaScript's actual semantics.
- [30 Seconds of Code](https://github.com/Chalarangelo/30-seconds-of-code) - Short, reusable snippets across languages.
- [First Contributions](https://github.com/firstcontributions/first-contributions) - A safe, guided first pull request for anyone new to open source.

---

## Awesome lists & discovery

- [Awesome](https://github.com/sindresorhus/awesome) - The index of indexes. Start any topic search here.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - The largest catalog of MCP servers, by category.
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) - Broad survey of agent products, frameworks and research.
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust) - Crates and tooling, curated by the community.
- [Awesome Go](https://github.com/avelino/awesome-go) - The canonical Go library list.
- [Awesome Python](https://github.com/vinta/awesome-python) - Frameworks, libraries and tools by domain.
- [Awesome Node.js](https://github.com/sindresorhus/awesome-nodejs) - Packages worth knowing, with quality filtering.
- [Awesome React](https://github.com/enaqx/awesome-react) - Libraries, tools and learning material.
- [Awesome TypeScript](https://github.com/dzharii/awesome-typescript) - Type-first libraries and utilities.
- [Awesome Vue](https://github.com/vuejs/awesome-vue) - Ecosystem resources for Vue and Nuxt.
- [Awesome Next.js](https://github.com/unicodeveloper/awesome-nextjs) - Starters, libraries and production examples.
- [The Book of Secret Knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) - A dense collection of sysadmin/DevOps snippets and references.
- [Best of ML Python](https://github.com/ml-tooling/best-of-ml-python) - Ranked, automatically scored machine-learning libraries.
- [AI Collection](https://github.com/ai-collection/ai-collection) - Directory of AI products by task.

---

## Free stuff for developers

- [Free for Dev](https://github.com/ripienaar/free-for-dev) - Enormous, actively maintained list of free tiers: hosting, CI, databases, monitoring, email.
- [Free Programming Books](https://github.com/EbookFoundation/free-programming-books) - Books, courses and cheat sheets, in dozens of languages.

---

## Contributing

This list is curated, not exhaustive-for-its-own-sake. A pull request gets merged when it adds something a working developer would actually install (there has to be a clear job it does better), links the canonical source rather than a mirror or blog post, fits an existing section in the one-line why-it-matters format without repeating an entry already here under another name, and is actually maintained — no commits in two years, or an archived repo, is a no.

Open an issue first if you're proposing a new category. Remove a stale entry with the same ease you'd add one; dead links get closed without discussion. The full guidelines, including the entry format, live in [CONTRIBUTING.md](CONTRIBUTING.md).

**Disclosure:** featured picks near the top are the maintainer's editorial recommendations, not paid placements or rankings. Some entries are projects by the same team; that's noted where it applies.

The list itself is released under [CC0 1.0](LICENSE); every project linked from it keeps its own license.
