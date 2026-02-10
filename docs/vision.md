# Agentic Workflow Vision

## The Problem

Today, Claude Code agentic infrastructure lives inside a single repository. We've built a mature system with 37 skills, 14 agents, and 8 hooks covering the full SDLC — but it's **locked inside one repo**.

Organizations with multiple repositories don't benefit from these refined patterns. Teams start from scratch, re-inventing workflows that already exist.

### Core Issues

1. **No sharing**: Skills are tightly coupled to source repository paths and conventions
2. **No versioning**: Skills evolve without tracking; changes break workflows silently
3. **No discoverability**: New team members don't know what exists or how to use it
4. **No reuse**: Each repo builds its own `.claude/` setup independently
5. **No quality control**: No review process or standards enforcement
6. **Platform coupling**: Skills reference repository-specific paths and services

## The Solution

`agentic-workflow` is the **centralized skills marketplace** — a single source of truth for Claude Code skills, agents, and hooks across all repositories in an organization.

### What It Does

- **Centralizes** reusable skills, agents, and hooks in one versioned repository
- **Distributes** marketplace content to consumer repos via sync tooling
- **Standardizes** skill structure, versioning, and documentation
- **Enables** teams to adopt proven workflows without reinvention

### Success Metrics

- **Adoption**: 3-5 repos using marketplace skills within 6 months
- **Reuse**: 80%+ of new repos start with marketplace skills vs. building from scratch
- **Quality**: All skills pass CI validation (frontmatter, structure, references)
- **Velocity**: Teams onboard to agentic workflows in <1 day vs. weeks

## Roadmap

### Phase 1: Foundation (Current)

**Goal**: Extract, generalize, and organize marketplace content

**Deliverables**:

- Skills extracted from source repository and organized by category
- Semantic versioning on all skills (`X.Y.Z`)
- Master catalog (`catalog.json`) tracking all components
- Sync tooling (`scripts/sync.sh`) to distribute to consumer repos
- Documentation and best practices in `memory/`

**Status**: In progress

### Phase 2: Adoption (Next)

**Goal**: Onboard initial consumer repos and validate the model

**Deliverables**:

- 3-5 repositories successfully using marketplace skills
- Repo-specific skill override mechanism (extend marketplace skills locally)
- CI checks for skill quality (frontmatter validation, structure checks)
- Automated changelog generation on version bumps

**Success Criteria**: At least 3 repos actively syncing and using marketplace skills

### Phase 3: Composition (Future)

**Goal**: Enable advanced skill composition and dependencies

**Deliverables**:

- Skill composition — combine multiple skills into custom workflows
- Skill dependencies — declare and resolve prerequisites
- Conditional skill loading — load skills based on repo tech stack
- Skill templates — parameterized skills for common patterns

**Success Criteria**: Teams compose custom workflows from marketplace building blocks

### Phase 4: Community (Future)

**Goal**: Scale to cross-team contributions and public sharing

**Deliverables**:

- Cross-team skill contribution workflow with review process
- Skill usage analytics and ratings
- Auto-generated documentation site from catalog
- Skill testing framework — validate skills produce expected outputs
- Public skill sharing (open source select skills)

**Success Criteria**: External contributions accepted, public skills available

## Design Principles

These principles guide all marketplace design decisions:

1. **Portability**: Skills use `$CLAUDE_PROJECT_DIR` and relative references — no hardcoded paths
2. **Versioning**: Every change gets a version bump; consumers pin specific versions
3. **Composability**: Skills can reference and chain other skills
4. **Documentation**: Every skill has frontmatter, description, and examples
5. **Reusability**: Agents work across repos with minimal adaptation
6. **Genericity**: Hooks use environment variables, not hardcoded paths
7. **Authority**: `catalog.json` is the single source of truth for what exists

## What Success Looks Like

In 1 months, a developer joining any repository can:

1. Run `bash scripts/sync.sh` to get proven agentic workflows
2. Browse `catalog.json` to discover available skills
3. Use skills immediately without understanding implementation details
4. Contribute improvements back to the marketplace
5. Compose custom workflows from marketplace building blocks

The marketplace becomes the **default starting point** for agentic workflows across the organization.
