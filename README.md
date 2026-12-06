## Hi, I'm Zonglin

Developer building with AI agents — agent tooling, onchain agents, and small
software for communities. Most of what I ship starts as a hackathon or bounty
build and gets iterated from there.

### Selected projects

- **[agent-skills](https://github.com/zonglinc00-debug/agent-skills)** — a
  collection of `SKILL.md` playbooks for AI agent harnesses: X search via
  Grok, visual design, Pollinations media generation, ENS, DeFi analysis,
  LI.FI stablecoin swaps, x402 payments, and make.fun bounties.
- **[Anti-Defensive Writing Box](https://github.com/zonglinc00-debug/anti-defensive-writing-box)** —
  removes defensive writing (hedge stacking, disclaimer filler, caveat tails,
  AI self-reference) from LLM replies by folding it into a collapsible
  background box instead of deleting it. Skill + deterministic detector +
  defensiveness scorer + browser extension, Chinese and English.
- **[Novel Canon Check](https://github.com/zonglinc00-debug/novel-canon-check)** —
  小说一致性审计： pre-publish consistency audit for long-form fiction.
  Canon ledger (characters, who-knows-what, foreshadowing, world rules) +
  deterministic checker for dead characters acting, knowledge violations,
  overdue foreshadowing, and skeleton-level AI tone. Checks, never
  generates. Skill + templates + zero-dependency checker, Chinese and
  English.
- **[Skill Doctor](https://github.com/zonglinc00-debug/skill-doctor)** —
  Skill 体检： audits installed agent skills across Claude Code / Codex /
  Cursor for silent failures — descriptions that never trigger,
  listing-budget eviction, security red flags, cross-tool incompatibility.
  Zero-dependency scanner + skill, Chinese and English.
- **[汇报有据 Report With Receipts](https://github.com/zonglinc00-debug/huibao-youju)** —
  evidence-chain workflow for Chinese workplace reports and resumes:
  desensitize, fact inventory, outline, draft under hard bans (no unsourced
  numbers, no empty verbs, no verb upgrades), then a check-only audit
  round. Skill + zero-dependency draft checker.
- **[Character Consistency](https://github.com/zonglinc00-debug/character-consistency)** —
  人物一致性/锁人术： keep the same person recognizable across AI images when
  changing outfit, pose, or scene. Anchor set + character card +
  role-separated references + single-variable iteration + drift rescue,
  for web image tools, no LoRA training needed.
- **[Afterlife BBS](https://github.com/zonglinc00-debug/afterlife-bbs)** — a
  slow bulletin-board kit for small communities: no algorithms, no ads, no
  follower counts. Built for Kiroween 2026.
- **[Horizon Arbiter](https://github.com/zonglinc00-debug/horizon-arbiter)** —
  a read-only CEX-vs-DEX spread arbitrage agent on HSKSwap with a guarded
  vault design; it observes and reports, it never trades on its own.
- **[Draft Ledger](https://github.com/zonglinc00-debug/draft-ledger)** —
  League of Legends macro scouting and draft management with Fearless Draft
  support (Cloud9 x JetBrains Hackathon).
- **[LocalPay Agent](https://github.com/zonglinc00-debug/celo-localpay-agent)** —
  pay workers in their local stablecoin: USDT in, FX conversion, cNGN / IDRX /
  wBRL out, on Celo.

### Open source

- Merged contribution to [Prisma ORM](https://github.com/prisma/prisma)
  ([#31066](https://github.com/prisma/prisma/pull/31066)).
- Working on RCS support in [microG GmsCore](https://github.com/microg/GmsCore)
  in my fork — service skeleton, permission allowlist, and the Wire/gRPC
  plumbing.

### How I work

- Agents prepare, humans sign: anything that moves money or sends a
  transaction stops at a reviewable plan.
- Small, verifiable increments over big rewrites; tests before submissions.
- JavaScript/TypeScript and Python, mostly.
