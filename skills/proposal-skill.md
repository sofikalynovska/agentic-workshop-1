---
name: proposal
description: Evidence-based proposal skill for evaluating technical decisions, library choices, and architectural changes. Every proposal requires proofs from codebase analysis, web sources, and opinions from big tech and frontier companies. Checks third-party maintainability, funding, bus factor, and long-term risks. Use this skill before making significant technical decisions.
---

# Proposal

Create evidence-based technical proposals with mandatory proof gathering from multiple sources. Every proposal must be backed by codebase analysis, web research, industry opinions, and long-term risk assessment.

## Overview

This skill produces **evidence-backed proposals** for technical decisions. Unlike the design skill (which defines architecture), this skill focuses on **proving or disproving** whether a specific approach, library, pattern, or technology is the right choice.

Every proposal answers: "Should we do X? Here is the evidence."

**Position in SDLC workflow:**

```
User Input --> requirements --> [proposal] --> design --> classify --> plan --> implement
                                    |
                                    +--> Can also be invoked standalone
```

## When to Use This Skill

### Required When

1. **New Third-Party Dependency** - Adding any library, framework, or service
2. **Technology Change** - Switching from one tool/pattern to another
3. **Architecture Decision** - Choosing between multiple valid approaches
4. **Migration Justification** - Proving a migration is worth the effort
5. **Build vs Buy** - Deciding whether to implement in-house or use external

### Skip When

- The decision is already made and approved
- Using well-established internal patterns
- Trivial dependency additions (e.g., adding a type package)
- Bug fixes or patches that don't introduce new tech

## Variables

- `branch_name`: Current git branch name (auto-detected)
- `descriptive_name`: $1 - Short name for the proposal (e.g., "tanstack-table", "redis-caching")
- `proposal_subject`: $2 (optional) - What is being proposed (e.g., "Replace date-fns with Temporal API")

## Instructions

### Step 1: Define the Proposal

Clearly state:
- **What** is being proposed
- **Why** the current approach is insufficient (or what gap exists)
- **Scope** of impact

### Step 2: Analyze the Codebase (PROOF: Codebase)

Search the actual codebase for evidence:

1. **Current usage patterns** - How is this area handled today?
2. **Affected surface area** - How many files, modules, tests would change?
3. **Existing dependencies** - What's already in `package.json`? Any overlap?
4. **Internal patterns** - Does the codebase already have conventions for this?
5. **Technical debt** - What pain points exist in the current approach?

```
PROOF REQUIREMENTS:
- List specific files and line numbers
- Show actual code snippets as evidence
- Count occurrences (e.g., "47 files import date-fns")
- Identify breaking change surface
```

### Step 3: Research Web Sources (PROOF: Web)

Gather data from authoritative web sources:

1. **Official documentation** - Current status, roadmap, breaking changes
2. **npm/bundlephobia** - Download trends, bundle size, dependencies
3. **GitHub repository** - Stars, issues, PRs, last commit, contributor count
4. **Benchmarks** - Performance comparisons from credible sources
5. **Security advisories** - Known CVEs, security audit history
6. **Community discussion** - Reddit, HN, Twitter/X, Discord sentiment

```
PROOF REQUIREMENTS:
- Include URLs for every claim
- Cite specific numbers (downloads/week, bundle size in KB)
- Reference dated benchmarks (no older than 18 months)
- Note any conflicting information found
```

### Step 4: Gather Industry Opinions (PROOF: Industry)

Research what established companies use and recommend:

#### Big Tech (pick at least 3 relevant)
- **Google** - What do they use/recommend? (Angular, Go decisions, AIP standards)
- **Meta** - What do they use/build? (React, Relay, internal tools)
- **Amazon/AWS** - What services/patterns do they promote?
- **Microsoft** - What do they invest in? (TypeScript, VS Code ecosystem)
- **Apple** - Relevant platform decisions
- **Netflix** - Architecture patterns, OSS contributions
- **Uber** - Infrastructure choices, OSS projects

#### Frontier Companies (pick at least 3 relevant)
- **Vercel** - Next.js ecosystem, edge computing, Turbopack
- **Cloudflare** - Workers, edge patterns, performance
- **Supabase** - Database, auth, real-time patterns
- **PlanetScale** - Database scaling, migration patterns
- **Fly.io** - Deployment, distributed systems
- **Railway/Render** - Platform patterns
- **Linear** - Product engineering practices
- **Stripe** - API design, SDK patterns
- **Tailwind Labs** - CSS/UI patterns
- **tRPC/Effect** - TypeScript ecosystem patterns

```
PROOF REQUIREMENTS:
- Cite actual blog posts, talks, or documentation
- Note whether company USES it in production vs merely recommends
- Identify if company has CONTRIBUTED to the technology
- Flag any company that has MIGRATED AWAY and why
```

### Step 5: Evaluate Third-Party Maintainability (CRITICAL)

For every proposed external dependency, assess:

#### Ownership & Governance
- **Who maintains it?** - Individual, company, foundation, community
- **Corporate backing** - Is it backed by a company? Which one? Are they profitable?
- **Governance model** - BDFL, committee, foundation (Apache, Linux, OpenJS)
- **License** - MIT, Apache-2.0, GPL, BSL - is it compatible?

#### Health Metrics
- **Bus factor** - How many core contributors? What if the top 1-2 leave?
- **Commit frequency** - Daily? Weekly? Last commit date?
- **Issue response time** - How fast are issues triaged?
- **Release cadence** - Regular releases or sporadic?
- **Breaking change history** - How often do major versions drop? Migration effort?

#### Funding & Sustainability
- **Funding model** - VC-backed, open-core, donations, corporate sponsor
- **Revenue source** - How does the project sustain itself?
- **OpenCollective/GitHub Sponsors** - What's the funding level?
- **Risk of rug-pull** - Could the license change? (see: HashiCorp, Elastic, Redis)

#### Ecosystem & Alternatives
- **Ecosystem size** - Plugins, integrations, community packages
- **Alternative options** - What else could we use? Why not those?
- **Migration path** - If this dies, how hard is it to switch?

```
MAINTAINABILITY VERDICT:
Rate each dependency: SAFE / ACCEPTABLE / RISKY / AVOID
- SAFE: Corporate-backed, foundation-governed, large contributor base
- ACCEPTABLE: Active community, multiple maintainers, stable funding
- RISKY: Single maintainer, no funding, sporadic updates
- AVOID: Abandoned, license concerns, known instability
```

### Step 6: Analyze Long-Term Risks

Assess risks over a 2-5 year horizon:

#### Technical Risks
- **Lock-in** - How coupled would we become? Can we swap later?
- **Compatibility** - Will it work with our stack in 2 years?
- **Performance at scale** - Will it hold up as data/traffic grows?
- **Upgrade burden** - How painful are major version upgrades historically?

#### Business Risks
- **Vendor dependency** - Single point of failure?
- **License change risk** - History of relicensing in this space?
- **Cost trajectory** - If paid, how have prices changed?
- **Talent availability** - Can we hire developers who know this?

#### Ecosystem Risks
- **Standards alignment** - Is this moving toward or away from web standards?
- **Framework coupling** - Is it tied to a specific framework that could fall out of favor?
- **Deprecation signals** - Any signs the maintainers are losing interest?

```
RISK MATRIX:
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
```

### Step 7: Write the Proposal

Compile all evidence into the Proposal Format below.

Save to: `docs/proposals/{descriptive-name}/{descriptive-name}-proposal.md`

Research artifacts save to: `docs/proposals/{descriptive-name}/{descriptive-name}-research.md`

### Step 8: Create Footprint and Update State

Document the proposal process and update state for workflow continuity.

## Proposal Format

```md
# Proposal: <title>

## Metadata

branch_name: `{branch-name}`
descriptive_name: `{descriptive-name}`
created: `{ISO 8601 timestamp}`
status: `draft` | `reviewed` | `approved` | `rejected`
decision: `pending` | `accepted` | `rejected` | `deferred`

## Executive Summary

**Proposal**: <one-sentence description of what is proposed>
**Recommendation**: <ADOPT / TRIAL / DEFER / REJECT>
**Confidence**: <HIGH / MEDIUM / LOW>
**Impact**: <HIGH / MEDIUM / LOW>

<3-5 sentence summary of the proposal and recommendation with key reasoning>

---

## 1. Problem Statement

### Current State
<what exists today, with codebase evidence>

### Pain Points
<specific problems, with evidence from codebase and team experience>

### Desired State
<what we want to achieve>

---

## 2. Proposed Solution

### Description
<detailed description of the proposal>

### Alternatives Considered

#### Alternative A: <name>
- **Description**: <what it is>
- **Pros**: <list>
- **Cons**: <list>
- **Why not chosen**: <specific reasoning>

#### Alternative B: <name>
...

#### Alternative C: Do Nothing
- **Description**: Keep current approach
- **Pros**: No migration cost, no risk
- **Cons**: <list current pain points>
- **Why not chosen**: <or why this is actually fine>

---

## 3. Evidence: Codebase Analysis

### Current Usage
<how this area is currently handled in the codebase>

### Affected Surface Area
- **Files impacted**: {count}
- **Modules affected**: {list}
- **Test files needing updates**: {count}

### Code Evidence
<specific file:line references, code snippets, grep results>

### Dependency Overlap
<existing deps that relate, potential conflicts>

---

## 4. Evidence: Web Sources

### Official Status
- **Latest version**: {version}
- **Release date**: {date}
- **Documentation quality**: {assessment}
- **Roadmap**: {key upcoming changes}

### Adoption Metrics
- **npm weekly downloads**: {number}
- **GitHub stars**: {number}
- **Bundle size**: {size} (minified + gzipped)
- **Dependencies**: {count} ({list critical ones})

### Benchmarks
<performance data with source URLs>

### Security
- **Known CVEs**: {count}
- **Last security audit**: {date or "none"}
- **Snyk/Socket score**: {if available}

### Community Sentiment
<summarized opinions from developer communities, with links>

---

## 5. Evidence: Industry Opinions

### Big Tech Usage

| Company | Uses It? | In Production? | Notes |
|---------|----------|----------------|-------|
| Google | {yes/no} | {yes/no} | {details} |
| Meta | {yes/no} | {yes/no} | {details} |
| Amazon | {yes/no} | {yes/no} | {details} |
| Microsoft | {yes/no} | {yes/no} | {details} |
| Netflix | {yes/no} | {yes/no} | {details} |

### Frontier Company Usage

| Company | Uses It? | In Production? | Notes |
|---------|----------|----------------|-------|
| {company} | {yes/no} | {yes/no} | {details} |

### Notable Endorsements or Rejections
<specific blog posts, talks, or statements from industry leaders>

### Migration Stories
<companies that adopted or abandoned this technology, with outcomes>

---

## 6. Third-Party Maintainability Assessment

### Ownership & Governance

| Aspect | Details |
|--------|---------|
| **Maintainer** | {individual/company/foundation} |
| **Corporate Backing** | {company name or "none"} |
| **Governance Model** | {BDFL/committee/foundation} |
| **License** | {license type} |
| **License Compatible** | {yes/no - with our stack} |

### Health Metrics

| Metric | Value | Assessment |
|--------|-------|------------|
| **Core Contributors** | {count} | {good/concerning} |
| **Bus Factor** | {number} | {safe/risky} |
| **Last Commit** | {date} | {active/stale} |
| **Open Issues** | {count} | {manageable/overwhelming} |
| **Issue Response Time** | {duration} | {fast/slow} |
| **Release Cadence** | {frequency} | {regular/sporadic} |

### Funding & Sustainability

| Aspect | Details |
|--------|---------|
| **Funding Model** | {VC/open-core/donations/corporate} |
| **Revenue Source** | {description} |
| **Funding Level** | {amount or assessment} |
| **Rug-Pull Risk** | {low/medium/high} |

### Maintainability Verdict: {SAFE / ACCEPTABLE / RISKY / AVOID}

---

## 7. Long-Term Risk Assessment

### Risk Matrix

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| {risk} | {low/med/high} | {low/med/high} | {strategy} |

---

## 8. Recommendation

### Decision: {ADOPT / TRIAL / DEFER / REJECT}

### Rationale
<summary of why, referencing key evidence>

### Conditions
<what must be true for this recommendation to hold>

### Next Steps
1. <action item>
2. <action item>
3. <action item>

### Review Date
<when to re-evaluate this decision>
```
