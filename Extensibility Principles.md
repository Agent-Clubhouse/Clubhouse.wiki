# Extensibility Principles

These five principles guide every architectural decision in Clubhouse. The first two shape how the team builds Clubhouse itself; the last three shape how the platform extends. Together they determine where features live, how APIs evolve, and when to say no.

## Principle 1: Agents Are First-Class Contributors

AI agents are not second-class automation bolted onto a human workflow. They are contributors with the same standing as any human developer. The codebase, tooling, and processes are designed so that agents can participate fully.

- **Worktree isolation.** Every durable agent gets its own git worktree and branch. Agents work in parallel without stepping on each other or on human work. This is the foundation — without isolation, multi-agent workflows are fragile.
- **Equal validation bar.** Agent-authored code goes through the same CI pipeline, the same test suite, the same review process. There is no shortcut for "it was written by an agent." If a human PR needs tests, an agent PR needs tests.
- **Docs for everyone.** Documentation is written for both human and agent readers. CLAUDE.md files, agent templates, and skills are first-class project artifacts — not afterthoughts. When an agent wakes up in a worktree, it should have everything it needs to be productive.
- **Automation by default.** If a workflow step can be automated, it should be. Clubhouse Mode materializes configuration. Skills encode repeatable tasks. The hook system enables real-time monitoring. The goal is to remove friction from agent participation, not to add ceremony.

## Principle 2: Extreme Bias for Test Coverage

Every change must include tests. This is not a guideline — it is a gate.

- **Every PR must include tests.** No exceptions. A feature without tests is not done. A bug fix without a regression test is not done. The CI pipeline (`validate.yml`) enforces this across all platforms.
- **All-platform CI.** Tests run on macOS, Windows, and Linux. A test that passes on one platform and fails on another is a bug, not a platform quirk.
- **Failing test = release blocker.** A failing test for a supported configuration is a release blocker. Tests are not aspirational — they are contractual.
- **API version contract tests.** Each supported plugin API version has tests covering its full surface. These tests prove that the version contract is being honored. See Principle 5 for why this matters.

### Why this matters for extensibility

Plugins depend on stable APIs. If the host can ship changes that quietly break supported API versions, plugin authors cannot trust the platform. Test coverage is not just about quality — it is the mechanism that makes the API contract credible.

## Principle 3: Opinions Are Opt-In

The way one person uses AI agents is not the way another will. Highly opinionated workflows are valuable — but only to the people who share those opinions. Baking them into the core turns a preference into an imposition.

- **The core host is unopinionated.** It provides capabilities, not workflows. It does not assume how you organize agents, what models you prefer, how you review output, or what a "good" session looks like.
- **Opinions belong in plugins.** A plugin can be as opinionated as it wants — that's the point. It can enforce a strict review flow, auto-organize agents by branch, require approval gates, or do nothing at all. Users install the opinions they agree with.
- **No default workflow is "correct."** If a feature assumes a specific way of working, it should be a plugin that users enable, not a core behavior that users endure. The test: would a reasonable user want to turn this off? If yes, it doesn't belong in core.
- **Diversity of use is a strength.** The goal is a platform where ten people can use Clubhouse in ten different ways and none of them are fighting the tool. The extensibility model exists to make this possible.

### The line between capability and opinion

A capability is: "you can run multiple agents concurrently."
An opinion is: "agents should be organized by git branch."

A capability is: "plugins can react to agent status changes."
An opinion is: "idle agents should be automatically paused after 5 minutes."

Capabilities go in the host. Opinions go in plugins. When in doubt, ask: does this help everyone, or does it help people who work like me? If the latter, it's a plugin.

This is why features like Automations, Issues tracking, and Wiki editing were migrated from core built-in plugins to the marketplace — they are valuable but opinionated. The three remaining built-in plugins (Hub, Terminal, Files) provide fundamental capabilities without imposing workflows.

## Principle 4: Change at the Least Obtrusive Layer

Make changes at the outermost layer that can support them. Each layer inward affects more users and is harder to reverse.

```
Community Plugin  →  Core Plugin  →  Plugin API  →  Core Feature  →  App Host
   (least)                                                           (most)
```

- A **community plugin** affects only users who install it. Ship here by default.
- A **core plugin** ships with Clubhouse but is optional. It affects users who enable it.
- A **plugin API change** affects every plugin author. Additive changes extend the current version; breaking changes require a new major version.
- A **core feature** is always on for everyone. It cannot be opted out of.
- An **app host change** alters the foundation that everything else runs on. It affects every user, every plugin, every workflow.

The further inward you go, the higher the burden of proof that the change belongs there.

### Why this matters

Clubhouse supports many diverse work patterns. A change that improves one workflow must not break another. Outer layers are isolated — a community plugin can be weird, opinionated, or experimental without risk to anyone else. Inner layers are shared — a host change that assumes a particular workflow forces that assumption on everyone.

Defaulting to the outermost viable layer keeps the blast radius small, keeps options open, and lets the ecosystem grow without centralizing every decision.

### In practice

The [[Plugin System]] provides 30 permissions and 20+ sub-APIs — enough surface area that most features can be built as community plugins without any core changes. The [[Orchestrator System]] is pluggable so new CLI backends can be added without modifying the host. [[Configuration and Customization]] features like themes, sound packs, and keyboard shortcuts are all user-controllable.

## Principle 5: Explicit Support, No Silent Regression

Be explicit about which API versions we support. Fully support the ones we claim. Never quietly break them.

- **Declare support explicitly.** The set of supported API versions is a source-of-truth list in code (`SUPPORTED_API_VERSIONS = [0.5, 0.6, 0.7, 0.8, 0.9]`), not something implied by which tests happen to pass. If a version is in the list, we support it. If it's not, we don't. (Note: v0.5 and v0.6 are deprecated and planned for removal in a future release.)
- **Supported means fully working.** Every method, type, and behavior documented for a supported version must work correctly. No stubs, no silent no-ops, no "mostly works." If we say we support v0.6, a v0.6 plugin runs exactly as v0.6 promises.
- **Tests prove the commitment.** Each supported version has tests covering its full surface. A failing test for a supported version is a release blocker. If you need to change an existing test to make your code work, you are making a breaking change — rev the version instead.
- **Reject what we don't support.** A plugin targeting an unsupported version is rejected at load time with a clear message. We don't load it and hope for the best.

### Corollary: Know when to let go

Supporting old versions has a real cost. When that cost begins to constrain the evolution of the platform — blocking new capabilities, requiring complex compatibility shims, or creating maintenance burden that slows everything else down — it is time to drop the old version.

Dropping a version is not a failure. Carrying a version we can't properly maintain is. A clean, announced drop is better than slow erosion where the version technically loads but subtly breaks.

### Relationship to Principle 4

This principle serves Principle 4. The layer model only works if plugin authors can trust the API layer beneath them. If we silently regress a supported version, plugins break through no fault of their own — and authors are forced to work around host instability instead of building on a stable platform. Explicit support and no-regression are what make the outer layers viable.
