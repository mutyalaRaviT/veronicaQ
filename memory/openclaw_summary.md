--- source: openclaw_summary.pdf pages: 5 ---

# OpenClaw / veronicaQ — Repository Summary
mutyala.ravit@gmail.com April 26, 2026 Contents

Overview This repository (08 veronicaQ src/) vendors the OpenClaw project — a personal, self-hosted AI assistant that speaks across the messaging channels you already use. The local launcher script ./veronicaQ is a thin wrapper that pins state to veronicaQ v1/ and execs the upstream openclaw CLI. OpenClaw is a multi-channel AI gateway: a lean TypeScript core orchestrates plugins for model providers (OpenAI, Anthropic, Google, Bedrock, . . . ), messaging channels (WhatsApp, Telegram, Slack, Discord, iMessage, . . . ), and tools (GitHub, Notion, Obsidian, web search, voice, image/video gen). Companion apps for macOS, iOS, Android render a live Canvas the assistant can drive. What veronicaQ actually is ./veronicaQ is 3 lines of bash: it sets OPENCLAW STATE DIR=$PWD/veronicaQ v1 and execs openclaw $@. The vendored src/ tree is the upstream openclaw/openclaw repo (version 2026.4.24). veronicaQ v1/ holds local workspace, agents, tasks, and logs. Repo at a glance OpenClaw is a large monorepo. Some headline counts: Metric Count TypeScript / TSX files 12,361 Test files (*.test.ts) 4,365 Markdown docs (docs/) Bundled plugins (extensions/) Skills (skills/) Native apps (apps/) Internal packages (packages/) Repo layout Top-level directories that matter when working in the repo: Architecture The architectural rule that shapes the codebase: the core must stay extension-agnostic. Bundled plugins live in extensions/ and are loaded through the same public SDK any third-party plugin would use — they get no special treatment from src/.

Path Role src/ Core TypeScript: gateway, channels, plugin loader, agents, CLI src/plugin-sdk/ Public plugin SDK — the stable seam plugins import ui/ Web frontend packages/ Internal shared packages (3) extensions/ Bundled plugins: providers, channels, tools (114) apps/, Swabble/ Native companion apps (macOS / iOS / Android) docs/ Documentation site source (451 md files) skills/ Skill packs / prompt-driven capabilities (53) scripts/ Build, install, postinstall, runtime helpers qa/, test/ Test fixtures, helpers, end-to-end harness vendor/, patches/ Vendored deps and pnpm patches Architectural invariants (from AGENTS.md)
1. Extensions cross into core only via openclaw/plugin-sdk/*, manifest metadata, and injected
runtime helpers. 2. Extensions must not import core src/** or another extension’s src/**. 3. Core code/tests must not deep-import plugin internals. 4. Channels (src/channels/**) are implementation details; plugin authors get SDK seams, not channel internals. 5. Gateway protocol changes are contract changes: additive first; incompatible changes need versioning + docs. 4.1 Layered components Layer Where it lives Owns Gateway protocol src/gateway/protocol/* Wire contract between core and clients Channels (impl.) src/channels/* WhatsApp, Slack, Discord transports Plugin loader src/plugins/* Manifest, registry, capability negotiation Plugin SDK src/plugin-sdk/* Public contract for all plugins Agents src/agents/* Inference loop, tool dispatch Provider plugins extensions/<provider>/ Auth, model catalog, runtime hooks Channel plugins extensions/<channel>/ Channel-specific onboarding + UI Bundled extensions (n = 114) extensions/ holds every bundled plugin. Roughly classified:

Number of bundled extensions Model providers Messaging channels Tools + integrations Voice / media Coding agents Memory + infra Extensions by category (n = 114) 5.1 Examples by category Category Representative plugins Model providers openai, anthropic, google, amazon-bedrock, mistral, deepseek, groq, ollama, xai, vertex Messaging channels whatsapp, telegram, slack, discord, signal, imessage, matrix, msteams, line, feishu Tools + integrations github, notion, obsidian, brave, exa, duckduckgo, firecrawl, perplexity, tavily Voice / media openai-whisper, deepgram, elevenlabs, comfy, fal, runway, voice-call, talk-voice Coding agents coding-agent, opencode, opencode-go, kilocode, kimi-coding, gemini Memory + infra memory-core, memory-lancedb, memory-wiki, qa-channel, qa-lab, shared, test-support Tech stack and commands Concern Choice Runtime Node 22+ (Bun supported) Package manager pnpm (workspaces) Language TypeScript (tsgo for typecheck) Tests Vitest, sharded by extension Lint oxlint (.oxlintrc.json) Format prettier-style via pnpm format Native apps Swift (.swiftlint.yml, .swiftformat) Distribution npm bin openclaw, Docker, Nix License MIT 6.1 Day-to-day commands

# Install + run the dev CLI
pnpm install pnpm openclaw onboard
# guided first -run setup
pnpm dev
# dev CLI
# Local
test/typecheck loop pnpm check:changed
# smart
gate (typecheck/lint + relevant tests) pnpm test:changed
# only
changed tests pnpm tsgo
# fastest
core typecheck pnpm check
# full prod sweep , no tests
# Local
veronicaQ launcher (this repo) ./ veronicaQ onboard
# exec
openclaw with state in ./ veronicaQ_v1 Listing 1: Most common commands Conventions worth knowing A few rules from AGENTS.md that affect almost every change: Rule Why it exists One PR = one issue/topic Bundled PRs blow up review cost PRs over ∼5,000 lines need exception Reviewer bandwidth File refs use repo-root paths e.g. extensions/telegram/src/index.ts:80, never ~/ Adding plugin/channel/app/doc Update .github/labeler.yml + matching GitHub labels New AGENTS.md Add a sibling CLAUDE.md symlink to it Prompt-cache rule Deterministic ordering for maps/registries before model payloads Use tsgo, not tsc --noEmit No new typecheck lanes; tsc only for declaration emit Local validation first Don’t burn CI/Blacksmith caches for routine iteration Closing note This is the upstream openclaw repo wrapped by a personal veronicaQ launcher — the value of the wrapper is that all local agent state, tasks, and logs live next to the source in veronicaQ v1/ rather than in a global config dir, which makes it portable and snapshot-friendly under git.sh.
