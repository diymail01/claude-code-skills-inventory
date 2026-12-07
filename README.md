# Claude Code Skills Inventory

All skills installed for the **nixos-setup-claude** project — NixOS ricing, system management, SDLC workflow, and development tooling.

**Total: 86 skills** from 12 source repos.

Skills are categorized by function below. Source attribution shows where each was installed from.

---

## NixOS & Nix Ecosystem (9 skills)

| Skill | Source | Description |
|-------|--------|-------------|
| `nixos-managing` | [michalzubkowicz/nixos-management-skill](https://github.com/michalzubkowicz/nixos-management-skill) | NixOS system management — rebuilding, configuring, deploying, installing, image building. Covers flakes, modules, secrets, VM management, disk imaging, remote deployment, impermanence, LUKS, and anti-patterns. |
| `ultimate-nixos` | [kaynetik/skills](https://skills.sh/kaynetik/skills/ultimate-nixos) | Comprehensive Nix ecosystem guidance — NixOS config, nixpkgs packaging, nix-darwin, Home Manager, flakes, derivations, module design, security hardening, and community processes. |
| `nix-best-practices` | [alleneubank/claude-code](https://skills.sh/alleneubank/claude-code/nix-best-practices) | Best practices for Nix flakes, overlays, shell.nix, and flake.nix files. |
| `nixos-best-practices` | [lihaoze123/my-claude-code](https://skills.sh/lihaoze123/my-claude-code/nixos-best-practices) | NixOS with flakes, managing overlays with home-manager useGlobalPkgs, structuring configurations. |
| `nix-dendritic-flake` | [kusold/agent-skills](https://skills.sh/kusold/agent-skills/nix-dendritic-flake) | Convert Nix flakes to dendritic pattern with flake-parts — every file is a top-level module. |
| `nix-flake-organization` | [darkmatter/skills](https://skills.sh/darkmatter/skills/nix-flake-organization) | Reorganize Nix flakes, NixOS/home-manager/nix-darwin modules into blueprint-style folder convention under nix/. |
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

## Matt Pocock Engineering Skills (54 skills)

All from [mattpocock/skills](https://github.com/mattpocock/skills) via `npx skills@latest add mattpocock/skills --all`.

| Skill | Description |
|-------|-------------|
| `setup-matt-pocock-skills` | Configure repo for engineering skills — issue tracker, triage labels, domain doc layout. |
| `ask-matt` | Router — ask which skill or flow fits your situation. |
| `grill-me` | Relentless interview to sharpen a plan or design. |
| `grill-with-docs` | Relentless interview that also creates ADRs and glossary entries as you go. |
| `grilling` | Grill the user relentlessly about a plan, decision, or idea. |
| `loop-me` | Grill about specs for workflows within this workspace. |
| `tdd` | Test-driven development — red-green-refactor, integration tests. |
| `code-review` | Review changes along Standards and Spec axes with parallel sub-agents. |
| `diagnosing-bugs` | Diagnosis loop for hard bugs and performance regressions. |
| `improve-codebase-architecture` | Scan codebase for deepening opportunities, present as visual HTML report. |
| `codebase-design` | Shared vocabulary for designing deep modules — interfaces, seams, testability. |
| `domain-modeling` | Build and sharpen a project's domain model — GLOSSARY.md and ADRs. |
| `prototype` | Build throwaway prototype to answer a design question. |
| `implement` | Implement work based on a spec or set of tickets. |
| `implement-spec` | Implement the result of /to-spec and /to-tickets in code. |
| `to-spec` | Turn conversation into a spec, publish to issue tracker. |
| `to-tickets` | Break plan/spec into tracer-bullet tickets with blocking edges. |
| `tasks-to-issues` | Convert task list into GitHub/GitLab/Jira/Linear issues. |
| `to-questionnaire` | Turn a decision into a questionnaire for someone else to fill in. |
| `triage` | Move issues/PRs through a triage state machine, categorise, verify, write agent-ready briefs. |
| `wayfinder` | Plan huge chunks of work as shared map of decision tickets. |
| `research` | Investigate questions against primary sources, capture as Markdown. |
| `teach` | Teach the user a new skill or concept within the workspace. |
| `handoff` | Compact current conversation into a handoff document for another agent. |
| `claude-handoff` | Hand conversation off to a fresh background agent. |
| `chief-of-staff` | Delegate work to subagents, remember lessons in a dated wiki. |
| `wizard` | Generate interactive bash wizard for steps only humans can perform. |
| `pr` | Write a PR body. |
| `retro` | Conduct a retrospective on a coding session. |
| `wait-what` | Stop — that last message didn't land: re-pitch it. |
| `writing-for-agents` | Writing documents for agents — skills, AGENTS.md, CLAUDE.md. |
| `writing-beats` | Assemble raw material into a journey of beats. |
| `writing-shape` | Shape raw material into an article, paragraph by paragraph. |
| `writing-fragments` | Mine raw fragments — exploration phase, no structure yet. |
| `perfect-docs` | Target state for library docs — quick starts, guides, reference, cross-links. |
| `software-factory` | Shared language for designing a software factory — tasks and services. |
| `third-party-ip-risk` | Review dependencies, licenses, IP risk, SBOM, provenance, vendor lock-in. |
| `characterization-testing` | Pin legacy behavior with characterization tests and golden masters. |
| `migrate-to-shoehorn` | Migrate test files from `as` assertions to @total-typescript/shoehorn. |
| `scaffold-exercises` | Create exercise directory structures with sections, problems, solutions. |
| `setup-pre-commit` | Set up Husky pre-commit hooks with lint-staged, type checking, tests. |
| `setup-ts-deep-modules` | Wire dependency-cruiser into TypeScript repo for deep modules. |

## SDLC & Delivery Process (14 skills)

All from [fareswebnet/ai-sdlc-skills](https://github.com/fareswebnet/ai-sdlc-skills) via `npx skills@latest add fareswebnet/ai-sdlc-skills --all`.

Note: Matt Pocock's repo also bundles many of these same SDLC skills. Both sources were installed; the final set is deduplicated on disk.

| Skill | Description |
|-------|-------------|
| `delivery-orchestrator` | Orchestrate end-to-end SDLC from idea to release and feedback. |
| `idea-framing` | Frame raw product idea into problem, audience, value proposition, alternatives, assumptions. |
| `prd-requirements` | Create and refine PRDs, user stories, assumptions, and out-of-scope decisions. |
| `bdd-specifications` | Behavior discovery, example mapping, Gherkin Given/When/Then as living documentation. |
| `architecture-rfc` | Write architecture RFCs with C4 diagrams, ADR candidates, trade-offs, and risks. |
| `delivery-roadmap-backlog` | Delivery roadmaps, prioritized backlogs, vertical slices, and ticket readiness checks. |
| `code-change-execution` | Implement scoped code changes preserving local patterns, tests, boundaries. |
| `test-strategy` | Test strategy across unit, integration, contract, e2e, exploratory, and non-functional tests. |
| `definition-of-done` | Definition of Done scaled by depth and risk, each criterion naming its proving evidence. |
| `delivery-retrospective` | Evidence-based retrospective after release, sprint, or incident. |
| `project-constitution` | Versioned constitution of non-negotiable engineering, quality, security, and AI principles. |
| `requirements-checklist` | Checklist testing quality of written requirements — completeness, clarity, measurability, edge cases. |
| `spec-clarification` | Resolve underspecified areas in a PRD or spec with high-impact questions. |
| `spec-convergence` | Compare code to spec, plan, and tasks — find what's built, partial, or missing. |
| `cross-artifact-analysis` | Read-only consistency audit across constitution, spec, plan, BDD, and tasks. |
| `subagent-driven-execution` | Execute task list with fresh subagent per task, parallelizing independent work. |
| `traceability-ledger` | Machine-checked chain from requirement to scenario, task, test, commit, and release. |
| `performance-budgets` | Performance budgets tied to SLOs and enforced in CI as failing gates. |
| `incident-support-feedback` | Incident response, postmortems, support ticket triage, bug reproduction, feedback loops. |
| `ux-product-design` | UX journeys, information architecture, flows, edge cases, onboarding, error/empty states. |
| `migration-strategy` | Choose modernization strategy (uplift, transform, reimagine, rehost, replace), order batches by risk. |
| `migration-batch-orchestration` | Run migration as vertical batches with measured exit criteria and verification gates. |
| `legacy-inventory-registry` | Frozen script-generated registry of everything callable/visible in a legacy system. |
| `legacy-reverse-engineering` | Recover legacy behavior from code, data, logs into business-rule matrix. |
| `legacy-stack-playbooks` | Stack-specific playbooks for IBM i, COBOL, Oracle PL/SQL, PHP Symfony, Java. |
| `legacy-usage-evidence` | Runtime evidence of what a legacy system really uses — flag dead/duplicated components. |
| `cutover-rollback` | Plan legacy-to-target cutover with strangler or parallel run, rehearsed rollback. |

---

## Installation Locations

| Location | Contents |
|----------|----------|
| `~/.claude/skills/nixos-managing/` | NixOS management skill (manual install from GitHub) |
| `~/nixos-setup-claude/.agents/skills/` | All other 85 skills (installed via `npx skills@latest`) |
| `~/nixos-setup-claude/.claude/skills/` | Symlinks to `.agents/skills/` for Claude Code discovery |

## Source Repositories

| Repository | Skills | Install Method |
|------------|--------|----------------|
| [mattpocock/skills](https://github.com/mattpocock/skills) | 54 | `npx skills@latest add mattpocock/skills --all` |
| [fareswebnet/ai-sdlc-skills](https://github.com/fareswebnet/ai-sdlc-skills) | 27 | `npx skills@latest add fareswebnet/ai-sdlc-skills --all` |
| [bagelhole/devops-security-agent-skills](https://github.com/bagelhole/devops-security-agent-skills) | 5 | `npx skills@latest add` per skill |
| [kusold/agent-skills](https://github.com/kusold/agent-skills) | 2 | `npx skills@latest add` per skill |
| [michalzubkowicz/nixos-management-skill](https://github.com/michalzubkowicz/nixos-management-skill) | 1 | `git clone` + manual copy to `~/.claude/skills/` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 1 | `npx skills@latest add` |
| [obra/superpowers](https://github.com/obra/superpowers) | 1 | `npx skills@latest add` |
| [alleneubank/claude-code](https://github.com/alleneubank/claude-code) | 1 | `npx skills@latest add` |
| [lihaoze123/my-claude-code](https://github.com/lihaoze123/my-claude-code) | 1 | `npx skills@latest add` |
| [kaynetik/skills](https://github.com/kaynetik/skills) | 1 | `npx skills@latest add` |
| [darkmatter/skills](https://github.com/darkmatter/skills) | 1 | `npx skills@latest add` |
| [dabstractor/hyprland-skill](https://github.com/dabstractor/hyprland-skill) | 1 | `npx skills@latest add` |
| [garriguesn/opencode-skills-cachyos-hyprland](https://github.com/garriguesn/opencode-skills-cachyos-hyprland) | 1 | `npx skills@latest add` |

Note: mattpocock/skills and fareswebnet/ai-sdlc-skills overlap — many SDLC skills appear in both repos. The 86 on-disk total is deduplicated.

---

*Generated 2026-12-07 by Claude Code for the nixos-setup-claude project.*
