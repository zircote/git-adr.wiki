# ADR Templates

git-adr supports multiple ADR template formats, each designed for different contexts and team needs. This guide helps you choose the right template and understand each format.

---

## Quick Comparison

| Template | Best For | Complexity | Time to Write |
|----------|----------|------------|---------------|
| **MADR** | General purpose, option analysis | Medium | 15-30 min |
| **Nygard** | Simple, quick decisions | Low | 5-15 min |
| **Y-Statement** | Rapid documentation, summaries | Very Low | 2-5 min |
| **Alexandrian** | Design patterns, complex systems | High | 30-60 min |
| **Business Case** | Stakeholder approval, budget requests | Medium-High | 30-60 min |
| **Planguage** | Performance, SLA, quality targets | High | 20-45 min |

---

## Choosing a Template

### Decision Tree

```
Start Here
    |
    v
Is this a quick, low-impact decision?
    |
    +-- YES --> Y-Statement (fast documentation)
    |
    +-- NO --> Does it need business/financial justification?
                    |
                    +-- YES --> Business Case
                    |
                    +-- NO --> Does it involve measurable quality targets?
                                    |
                                    +-- YES --> Planguage
                                    |
                                    +-- NO --> Are you evaluating multiple options?
                                                    |
                                                    +-- YES --> MADR
                                                    |
                                                    +-- NO --> Is it a recurring pattern?
                                                                    |
                                                                    +-- YES --> Alexandrian
                                                                    |
                                                                    +-- NO --> Nygard (simple & universal)
```

---

## Setting Your Default Template

```bash
# Set default template for the repository
git adr config set adr.template madr

# Override for a single ADR
git adr new "My Decision" --template nygard

# Preview a template before creating
git adr new "Test" --preview --template business
```

---

## Template Details

### MADR (Markdown Any Decision Records)

**Origin:** Developed by Oliver Kopp and contributors at the ADR GitHub organization (2017-present). The most widely adopted ADR format in the open-source community.

**When to Use:**
- Teams that need to evaluate and document multiple alternatives
- Organizations requiring audit trails of option analysis
- Decisions where stakeholders need to understand "why not" the alternatives
- Any team size, particularly valuable for distributed teams

**Structure:**

```markdown
# [Title]

## Status

[proposed | accepted | deprecated | superseded]

## Context

[Problem description and background]

## Decision

[What was decided]

## Consequences

### Positive
- [Benefits]

### Negative
- [Drawbacks]

### Neutral
- [Other impacts]

## Options Considered

### Option 1: [Name]
**Pros:** [List]
**Cons:** [List]

### Option 2: [Name]
**Pros:** [List]
**Cons:** [List]

## Decision Outcome

Chosen option: "[Name]", because [justification].

## More Information

[Links, references, related ADRs]
```

**Pros:**
- Structured option analysis encourages thorough evaluation
- Clear decision outcome with explicit justification
- Separated positive/negative/neutral consequences aid impact assessment

**Cons:**
- Can feel heavy for simple or obvious decisions
- Requires more time investment than simpler formats

---

### Nygard (Original ADR)

**Origin:** Created by Michael Nygard in his seminal 2011 blog post "Documenting Architecture Decisions." This is the original ADR format.

**When to Use:**
- Teams new to ADRs who want a gentle starting point
- Quick decisions that don't require extensive option analysis
- Small teams with high-bandwidth communication
- Retrofitting decisions that were made verbally

**Structure:**

```markdown
# [Title]

## Status

[proposed | accepted | deprecated | superseded]

## Context

[Problem description and why the decision is needed]

## Decision

[What was decided and why]

## Consequences

[Outcomes - both good and bad]
```

**Pros:**
- Extremely low barrier to entry
- Fast to write (5-15 minutes)
- Easy to read and review
- Focuses on what matters: context and consequences

**Cons:**
- No structure for comparing options
- May be too brief for complex decisions

---

### Y-Statement

**Origin:** Developed by Olaf Zimmermann at the University of Applied Sciences of Eastern Switzerland (2013).

**When to Use:**
- Rapid documentation during fast-moving development
- Summary records when full documentation isn't practical
- Index of decisions with links to detailed docs elsewhere
- Teams that value brevity

**Structure:**

```markdown
# [Title]

## Status

[status]

## Decision

In the context of [situation],
facing [problem/concern],
we decided to [decision],
to achieve [goal/benefit],
accepting [tradeoff/consequence].

## More Information

[Links, references]
```

**Pros:**
- Fastest format to write (2-5 minutes)
- Forces clarity through constraint
- Easy to scan when reviewing many decisions

**Cons:**
- Limited space for nuance or detailed analysis
- Can feel forced for complex decisions

---

### Alexandrian

**Origin:** Inspired by Christopher Alexander's "A Pattern Language" (1977). Treats decisions as patterns.

**When to Use:**
- Establishing reusable architectural patterns
- Complex systems with many competing constraints
- Teams with strong architecture practices
- Decisions that will be referenced as precedents

**Structure:**

```markdown
# [Title]

## Status

[status]

## Context

[Background and situation]

## Forces

- **[Force 1]**: [Description]
- **[Force 2]**: [Description]
- **[Force 3]**: [Description]

## Problem

[Clear problem statement]

## Solution

[The approach taken]

## Resulting Context

[How the context changes after applying the solution]

## Related Patterns

- [Links to related ADRs or external patterns]
```

**Pros:**
- Rich context helps readers understand the full picture
- Forces section makes constraints explicit
- Problem/Solution separation clarifies thinking
- Excellent for establishing reusable patterns

**Cons:**
- Takes longer to write thoroughly
- "Forces" section can be difficult to identify
- May feel overly formal for simple decisions

---

### Business Case

**Origin:** Derived from traditional business case documentation practices, adapted for architectural decisions.

**When to Use:**
- Decisions requiring budget approval
- Changes with significant cost implications
- Enterprise environments with formal governance
- Vendor selection or technology procurement

**Structure:**

```markdown
# [Title]

## Status

[status]

## Executive Summary

[2-3 sentence summary for executives]

## Business Context

[Business drivers and strategic alignment]

## Problem Statement

[Clear articulation of the business problem]

## Proposed Solution

[Technical solution summary]

## Options Analysis

### Option 1: [Name]
**Cost:** [Estimate]
**Time:** [Timeline]
**Risk:** [Assessment]
**Pros/Cons:** [Summary]

### Option 2: [Name]
[Same structure]

## Financial Impact

| Category | Year 1 | Year 2 | Year 3 |
|----------|--------|--------|--------|
| [Costs]  | $X     | $Y     | $Z     |

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| [Risk 1] | [H/M/L] | [H/M/L] | [Strategy] |

## Implementation Plan

[Phased approach with milestones]

## Approval

| Role | Name | Date | Decision |
|------|------|------|----------|
| [Approver] | | | |
```

**Pros:**
- Bridges technical and business stakeholders
- Explicit financial analysis supports budget requests
- Risk assessment demonstrates due diligence
- Approval table creates accountability

**Cons:**
- Heavyweight for routine technical decisions
- Financial estimates may become outdated
- May require business analyst support

---

### Planguage

**Origin:** Developed by Tom Gilb in "Competitive Engineering" (2005). Focuses on quantified, measurable outcomes.

**When to Use:**
- Performance and scalability decisions
- SLA and reliability targets
- Security and compliance requirements
- Decisions with quantifiable success criteria

**Structure:**

```markdown
# [Title]

## Status

[status]

## Tag

[Unique identifier]

## Gist

[One-sentence summary]

## Background

[Detailed context]

## Scale

[Unit of measurement]

## Meter

[How it will be measured]

## Past

[Current state / baseline]

## Must

[Minimum acceptable levels]

## Plan

[Target levels]

## Wish

[Stretch goals]

## Assumptions

[What must be true]

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [Effect] | [Strategy] |
```

**Pros:**
- Objective, measurable success criteria
- Clear distinction between minimum and target
- Excellent for tracking progress over time
- Forces concrete thinking about "good"

**Cons:**
- Requires ability to measure what you specify
- Not suitable for qualitative decisions
- Learning curve for Planguage vocabulary

---

## Converting Between Templates

Convert an existing ADR to a different format:

```bash
git adr convert 20250115-use-postgresql --to nygard
```

The original is preserved; conversion creates a new version in the target format.

---

## Custom Templates

Create organization-specific templates by placing template files in:

- Repository: `.git-adr/templates/your-format.md`
- User-level: `~/.config/git-adr/templates/your-format.md`
- System-level: `/etc/git-adr/templates/your-format.md`

### Template Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{title}` | ADR title | "Use PostgreSQL" |
| `{status}` | Current status | "proposed" |
| `{id}` | ADR identifier | "20250115-use-postgresql" |
| `{date}` | Creation date | "2025-01-15" |
| `{tags}` | Comma-separated tags | "database, infrastructure" |
| `{deciders}` | Decision makers | "Alice, Bob" |
| `{supersedes}` | ID of superseded ADR | "20240601-use-mysql" |

### Example Custom Template (RFC-Style)

```markdown
# RFC: {title}

**RFC ID**: {id}
**Status**: {status}
**Author(s)**: {deciders}
**Created**: {date}
**Tags**: {tags}

## Abstract

<!-- 2-3 sentence summary -->

## Motivation

<!-- Why is this change necessary? -->

## Detailed Design

<!-- Technical details -->

## Alternatives Considered

<!-- Other approaches evaluated -->

## Unresolved Questions

<!-- Open issues -->
```

---

## Best Practices

### Template Selection by Team Size

| Team Size | Recommended Templates |
|-----------|----------------------|
| 1-3 developers | Nygard, Y-Statement |
| 4-10 developers | MADR, Nygard |
| 10+ developers | MADR, Business Case |
| Enterprise | Business Case, Planguage |

### Template Selection by Decision Type

| Decision Type | Recommended Template |
|---------------|---------------------|
| Technology choice | MADR |
| Quick technical fix | Nygard |
| Performance target | Planguage |
| Vendor selection | Business Case |
| Design pattern | Alexandrian |
| Meeting note | Y-Statement |

---

## See Also

- [[Getting Started]] - Your first ADR
- [[Commands Reference]] - Using `--template` flag
- [[Configuration Guide]] - Setting default template
