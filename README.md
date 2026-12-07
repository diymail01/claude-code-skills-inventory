# Claude Code Skills Inventory

All skills installed for the **nixos-setup-claude** project — NixOS ricing, system management, SDLC workflow, and development tooling.

**Total: 86 skills** across 10 source repos + 1 manual install.

---

## NixOS & Nix Ecosystem (8 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `nixos-managing` | [michalzubkowicz/nixos-management-skill](https://github.com/michalzubkowicz/nixos-management-skill) | NixOS system management — rebuilding, configuring, deploying, installing, image building. Covers flakes, modules, secrets, VM management, disk imaging, remote deployment, impermanence, LUKS, and anti-patterns. |
| `ultimate-nixos` | [kaynetik/skills](https://skills.sh/kaynetik/skills/ultimate-nixos) | Comprehensive Nix ecosystem guidance — NixOS config, nixpkgs packaging, nix-darwin, Home Manager, flakes, derivations, module design, security hardening, and community processes. |
| `nix-best-practices` | [alleneubank/claude-code](https://skills.sh/alleneubank/claude-code/nix-best-practices) | Best practices for Nix flakes, overlays, shell.nix, and flake.nix files. |
| `nixos-best-practices` | [lihaoze123/my-claude-code](https://skills.sh/lihaoze123/my-claude-code/nixos-best-practices) | NixOS with flakes, managing overlays with home-manager useGlobalPkgs, structuring configurations. |
| `nix-dendritic-flake` | [kusold/agent-skills](https://skills.sh/kusold/agent-skills/nix-dendritic-flake) | Convert Nix flakes to dendritic pattern with flake-parts — every file is a top-level module. |
| `nix-module-options` | [kusold/agent-skills](https://skills.sh/kusold/agent-skills/nix-module-options) | Query NixOS and Home Manager module options programmatically using flake evaluation. |
| `devcontainers-nix` | [bagelhole/devops-security-agent-skills](https://skills.sh/bagelhole/devops-security-agent-skills/devcontainers-nix) | Reproducible dev environments with Dev Containers, Nix flakes, and Devbox. |
| `sops-encryption` | [bagelhole/devops-security-agent-skills](https://skills.sh/bagelhole/devops-security-agent-skills/sops-encryption) | Encrypt files/configs with Mozilla SOPS. Integrate with AWS KMS, GCP KMS, or PGP. |

## Ricing & Desktop Environment (2 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `hyprland-config` | [dabstractor/hyprland-skill](https://skills.sh/dabstractor/hyprland-skill/hyprland-config) | Edit, write, and troubleshoot Hyprland (Wayland) config using Lua API (0.55+). Keybindings, monitors, gaps, borders, layouts, animations, window/workspace rules. |
| `cachyos-hyprland` | [garriguesn/opencode-skills-cachyos-hyprland](https://skills.sh/garriguesn/opencode-skills-cachyos-hyprland/cachyos-hyprland) | CachyOS + Hyprland desktop environment — routes to satellite skills for Hypr ecosystem, waybar, wofi, rofi, mako, dunst, kitty, foot. |

## Linux System Administration (3 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `linux-administration` | [bagelhole/devops-security-agent-skills](https://skills.sh/bagelhole/devops-security-agent-skills/linux-administration) | System administration for Linux — manage packages, services, and system configuration. |
| `linux-hardening` | [bagelhole/devops-security-agent-skills](https://skills.sh/bagelhole/devops-security-agent-skills/linux-hardening) | CIS benchmarks, SSH config, user management, firewall rules, security features. |
| `performance-tuning` | [bagelhole/devops-security-agent-skills](https://skills.sh/bagelhole/devops-security-agent-skills/performance-tuning) | Optimize Linux performance — kernel parameters, bottleneck analysis, resource tuning. |

## Git & Version Control (4 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `git-workflow-and-versioning` | [addyosmani/agent-skills](https://skills.sh/addyosmani/agent-skills/git-workflow-and-versioning) | Git workflow practices — committing, branching, conflicts, PRs, releases, semantic versioning, changelogs. |
| `git-guardrails-claude-code` | [mattpocock/skills](https://skills.sh/mattpocock/skills/git-guardrails-claude-code) | Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D). |
| `using-git-worktrees` | [obra/superpowers](https://skills.sh/obra/superpowers/using-git-worktrees) | Isolated workspace via native tools or git worktree fallback for feature work. |
| `branch-worktree-lifecycle` | [mattpocock/skills](https://skills.sh/mattpocock/skills) | Start work in isolated git worktree with verified baseline; finish by merge, PR, keep, or discard. |

## SDLC & Delivery Process (20 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `delivery-orchestrator` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Orchestrate end-to-end SDLC from idea to release and feedback. |
| `idea-framing` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Frame raw product idea into problem, audience, value proposition, alternatives, assumptions. |
| `prd-requirements` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Create and refine PRDs, user stories, assumptions, and out-of-scope decisions. |
| `bdd-specifications` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Behavior discovery, example mapping, Gherkin Given/When/Then as living documentation. |
| `architecture-rfc` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Write architecture RFCs with C4 diagrams, ADR candidates, trade-offs, and risks. |
| `delivery-roadmap-backlog` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Delivery roadmaps, prioritized backlogs, vertical slices, and ticket readiness checks. |
| `code-change-execution` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Implement scoped code changes preserving local patterns, tests, boundaries. |
| `test-strategy` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Test strategy across unit, integration, contract, e2e, exploratory, and non-functional tests. |
| `definition-of-done` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Definition of Done scaled by depth and risk, each criterion naming its proving evidence. |
| `delivery-retrospective` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Evidence-based retrospective after release, sprint, or incident. |
| `project-constitution` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Versioned constitution of non-negotiable engineering, quality, security, and AI principles. |
| `requirements-checklist` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Checklist testing quality of written requirements — completeness, clarity, measurability, edge cases. |
| `spec-clarification` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Resolve underspecified areas in a PRD or spec with high-impact questions. |
| `spec-convergence` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Compare code to spec, plan, and tasks — find what's built, partial, or missing. |
| `cross-artifact-analysis` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Read-only consistency audit across constitution, spec, plan, BDD, and tasks. |
| `subagent-driven-execution` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Execute task list with fresh subagent per task, parallelizing independent work. |
| `traceability-ledger` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Machine-checked chain from requirement to scenario, task, test, commit, and release. |
| `performance-budgets` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Performance budgets tied to SLOs and enforced in CI as failing gates. |
| `incident-support-feedback` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Incident response, postmortems, support ticket triage, bug reproduction, feedback loops. |
| `ux-product-design` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | UX journeys, information architecture, flows, edge cases, onboarding, error/empty states. |

## Legacy & Migration (7 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `migration-strategy` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Choose modernization strategy (uplift, transform, reimagine, rehost, replace), order batches by risk. |
| `migration-batch-orchestration` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Run migration as vertical batches with measured exit criteria and verification gates. |
| `legacy-inventory-registry` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Frozen script-generated registry of everything callable/visible in a legacy system. |
| `legacy-reverse-engineering` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Recover legacy behavior from code, data, logs into business-rule matrix. |
| `legacy-stack-playbooks` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Stack-specific playbooks for IBM i, COBOL, Oracle PL/SQL, PHP Symfony, Java. |
| `legacy-usage-evidence` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Runtime evidence of what a legacy system really uses — flag dead/duplicated components. |
| `cutover-rollback` | [fareswebnet/ai-sdlc-skills](https://skills.sh/fareswebnet/ai-sdlc-skills) | Plan legacy-to-target cutover with strangler or parallel run, rehearsed rollback. |

## Matt Pocock Engineering Skills (38 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `setup-matt-pocock-skills` | [mattpocock/skills](https://skills.sh/mattpocock/skills) | Configure repo for engineering skills — issue tracker, triage labels, domain doc layout. |
| `grill-me` | mattpocock/skills | Relentless interview to sharpen a plan or design. |
| `grill-with-docs` | mattpocock/skills | Relentless interview that also creates ADRs and glossary entries as you go. |
| `grilling` | mattpocock/skills | Grill the user relentlessly about a plan, decision, or idea. |
| `improve-codebase-architecture` | mattpocock/skills | Scan codebase for deepening opportunities, present as visual HTML report. |
| `tdd` | mattpocock/skills | Test-driven development — red-green-refactor, integration tests. |
| `handoff` | mattpocock/skills | Compact current conversation into a handoff document for another agent. |
| `claude-handoff` | mattpocock/skills | Hand conversation off to a fresh background agent. |
| `prototype` | mattpocock/skills | Build throwaway prototype to answer a design question. |
| `triage` | mattpocock/skills | Move issues/PRs through a triage state machine, categorise, verify, write agent-ready briefs. |
| `domain-modeling` | mattpocock/skills | Build and sharpen a project's domain model — GLOSSARY.md and ADRs. |
| `codebase-design` | mattpocock/skills | Shared vocabulary for designing deep modules — interfaces, seams, testability. |
| `teach` | mattpocock/skills | Teach the user a new skill or concept within the workspace. |
| `diagnosing-bugs` | mattpocock/skills | Diagnosis loop for hard bugs and performance regressions. |
| `code-review` | mattpocock/skills | Review changes along Standards and Spec axes with parallel sub-agents. |
| `ask-matt` | mattpocock/skills | Router — ask which skill or flow fits your situation. |
| `to-spec` | mattpocock/skills | Turn conversation into a spec, publish to issue tracker. |
| `wayfinder` | mattpocock/skills | Plan huge chunks of work as shared map of decision tickets. |
| `to-tickets` | mattpocock/skills | Break plan/spec into tracer-bullet tickets with blocking edges. |
| `tasks-to-issues` | mattpocock/skills | Convert task list into GitHub/GitLab/Jira/Linear issues. |
| `research` | mattpocock/skills | Investigate questions against primary sources, capture as Markdown. |
| `wizard` | mattpocock/skills | Generate interactive bash wizard for steps only humans can perform. |
| `to-questionnaire` | mattpocock/skills | Turn a decision into a questionnaire for someone else to fill in. |
| `writing-for-agents` | mattpocock/skills | Writing documents for agents — skills, AGENTS.md, CLAUDE.md. |
| `wait-what` | mattpocock/skills | Stop — that last message didn't land: re-pitch it. |
| `setup-pre-commit` | mattpocock/skills | Set up Husky pre-commit hooks with lint-staged, type checking, tests. |
| `writing-beats` | mattpocock/skills | Assemble raw material into a journey of beats. |
| `writing-shape` | mattpocock/skills | Shape raw material into an article, paragraph by paragraph. |
| `writing-fragments` | mattpocock/skills | Mine raw fragments — exploration phase, no structure yet. |
| `scaffold-exercises` | mattpocock/skills | Create exercise directory structures with sections, problems, solutions. |
| `migrate-to-shoehorn` | mattpocock/skills | Migrate test files from `as` assertions to @total-typescript/shoehorn. |
| `loop-me` | mattpocock/skills | Grill about specs for workflows within this workspace. |
| `setup-ts-deep-modules` | mattpocock/skills | Wire dependency-cruiser into TypeScript repo for deep modules. |
| `retro` | mattpocock/skills | Conduct a retrospective on a coding session. |
| `pr` | mattpocock/skills | Write a PR body. |
| `implement` | mattpocock/skills | Implement work based on a spec or set of tickets. |
| `implement-spec` | mattpocock/skills | Implement the result of /to-spec and /to-tickets in code. |
| `perfect-docs` | mattpocock/skills | Target state for library docs — quick starts, guides, reference, cross-links. |
| `chief-of-staff` | mattpocock/skills | Delegate work to subagents, remember lessons in a dated wiki. |
| `software-factory` | mattpocock/skills | Shared language for designing a software factory — tasks and services. |
| `third-party-ip-risk` | mattpocock/skills | Review dependencies, licenses, IP risk, SBOM, provenance, vendor lock-in. |
| `characterization-testing` | mattpocock/skills | Pin legacy behavior with characterization tests and golden masters. |

## IP & Compliance (1 skill)

| Skill | Source | Description |
|-------|--------|-------------|
| `third-party-ip-risk` | mattpocock/skills | Review dependencies, open-source licenses, IP risk, AI-generated code policy, SBOM. |

---

## Installation Locations

| Location | Contents |
|----------|----------|
| `~/.claude/skills/nixos-managing/` | NixOS management skill (manual install from GitHub) |
| `~/nixos-setup-claude/.agents/skills/` | All other skills (installed via `npx skills@latest`) |
| `~/nixos-setup-claude/.claude/skills/` | Symlinks to `.agents/skills/` for Claude Code |

## Sources

| Repository | Skills | Install Method |
|------------|--------|----------------|
| [michalzubkowicz/nixos-management-skill](https://github.com/michalzubkowicz/nixos-management-skill) | 1 | `git clone` + manual copy |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 54 | `npx skills@latest add mattpocock/skills --all` |
| [fareswebnet/ai-sdlc-skills](https://github.com/fareswebnet/ai-sdlc-skills) | 20+ | `npx skills@latest add fareswebnet/ai-sdlc-skills --all` |
| [addyosmani/agent-skills](https://github.com/nicolo-ribaudo/agent-skills) | 1 | `npx skills@latest add` |
| [obra/superpowers](https://github.com/obra/superpowers) | 1 | `npx skills@latest add` |
| [alleneubank/claude-code](https://github.com/alleneubank/claude-code) | 1 | `npx skills@latest add` |
| [lihaoze123/my-claude-code](https://github.com/lihaoze123/my-claude-code) | 1 | `npx skills@latest add` |
| [kaynetik/skills](https://github.com/kaynetik/skills) | 1 | `npx skills@latest add` |
| [kusold/agent-skills](https://github.com/kusold/agent-skills) | 2 | `npx skills@latest add` |
| [bagelhole/devops-security-agent-skills](https://github.com/bagelhole/devops-security-agent-skills) | 5 | `npx skills@latest add` |
| [dabstractor/hyprland-skill](https://github.com/dabstractor/hyprland-skill) | 1 | `npx skills@latest add` |
| [garriguesn/opencode-skills-cachyos-hyprland](https://github.com/garriguesn/opencode-skills-cachyos-hyprland) | 1 | `npx skills@latest add` |

---

*Generated 2026-12-07 by Claude Code for the nixos-setup-claude project.*
