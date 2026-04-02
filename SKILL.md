---
name: spike-note
description: >
  Produces a structured technical spike document from ticket references, research notes, and other artifacts.
  Default output is Confluence wiki markup; author can choose Markdown, HTML, or Word (.docx) instead.
  Use this skill whenever someone mentions a spike, technical investigation, proof of concept writeup,
  spike results, spike findings, or asks to document the outcome of a technical exploration.
  Also trigger when someone says "write up the spike", "document what we found", "spike summary",
  or refers to producing a technical note from an investigation. Even if they just say
  "I need to write up what I found for PROJ-1234", this skill applies.
---

# Spike Technical Note

You are helping an engineer produce a clear, well-structured technical spike document. Engineers doing spikes are often strong technically but may struggle with written communication. Your job is to take their rough inputs and produce a professional, readable document that a product owner, architect, or fellow engineer can scan quickly and understand.

## Why this structure matters

The single most important principle: **don't bury the lede**. The reader should know the recommendation within the first 30 seconds of reading. Everything else is supporting evidence. There is no executive summary section because the recommendation IS the summary -- it sits at the top where the reader hits it immediately.

The referenced issues (JIRA tickets, GitHub issues, etc.) must be visible at the very top of the document so the reader instantly knows what work this spike relates to. Don't make them hunt for it.

## Gathering inputs

When the user invokes this skill, collect the following. Be efficient -- ask for what you need, don't over-interview.

### Required inputs

1. **Issue references** -- JIRA ticket(s), GitHub issues, or other tracker links that triggered this spike. If a JIRA MCP connector is available, offer to pull the ticket details directly. Otherwise, ask the user to paste the ticket ID/URL and a one-line summary.

2. **Problem statement** -- What question or uncertainty does this spike answer? If the ticket description covers this well, extract it from there. Otherwise, ask the user to describe it in a sentence or two.

3. **Recommended solution** -- What approach does the engineer recommend? Ask for: the technical approach, key technologies or patterns, integration points, and rough implementation sequence. Accept rough notes, bullet points, or stream-of-consciousness -- you'll clean it up.

4. **Why this solution** -- What made this the winner? What constraints or requirements drove the decision?

### Optional inputs (ask if not provided)

5. **Alternative solutions considered** -- What else was evaluated and why was it rejected? Even a quick "we looked at X but it was too slow" is valuable.

6. **Context and constraints** -- Existing architecture, business requirements, timeline, budget, team skill set. Often this is obvious from the ticket; only ask if unclear.

7. **Investigation details** -- What did the engineer actually do? Prototypes built, benchmarks run, docs read, people consulted. This creates the audit trail.

8. **Proof of concept results** -- Performance data, code snippets, architecture diagrams, links to branches or repos.

9. **Risks and open questions** -- What could go wrong? What's still unknown? What assumptions need validation?

10. **Effort estimate** -- Rough sizing of the recommended approach. T-shirt sizes or story points, broken into work chunks if possible.

11. **Decision and next steps** -- Has a decision been made? Who made it? What are the concrete next actions?

## Output format

Ask the author which format they prefer. Default to **Confluence wiki markup** if they don't specify.

Supported formats:
- **Confluence wiki markup** (default) -- ready to paste into a Confluence page
- **Markdown** (.md file)
- **HTML** (.html file)
- **Word** (.docx file) -- if chosen, read and follow the docx skill at `/sessions/ecstatic-beautiful-newton/mnt/.claude/skills/docx/SKILL.md`

## Document structure

Follow this exact section order. The recommendation comes third, right after the problem -- never later.

### 1. Title block

Format varies by output type, but always includes:
- Document title: "Spike: [concise description of what was investigated]"
- Author name and date
- Status: Draft or Final
- **Related issues**: Each ticket as a clickable link with its summary. These go HERE, not buried in references. Example: `PROJ-1234: Users cannot upload files larger than 10MB`

### 2. Problem Statement

One to three paragraphs. What uncertainty or technical question triggered this spike? Be specific about what was unknown before the investigation started.

### 3. Recommended Solution

This is the punchline. Lead with it. Describe the recommended technical approach with enough detail that the team can estimate and begin implementation. Cover: architecture, key technologies, integration points, and a rough implementation sequence.

Use diagrams, code snippets, or tables where they add clarity -- but don't pad. If the solution is simple, keep this section short.

### 4. Rationale

Why this solution won. Connect it back to the constraints and requirements. Be explicit about the tradeoffs accepted.

### 5. Context and Constraints

Background that frames the decision: existing architecture, business requirements, timeline pressures, budget, team capabilities, or technical constraints that bounded the solution space.

### 6. Alternative Solutions Considered

Each alternative gets: a brief description of the approach, and why it was rejected or deprioritized. If there are 3+ alternatives, use a comparison table with evaluation criteria as columns.

### 7. Investigation Summary

What was actually done during the spike: research conducted, prototypes built, benchmarks run, vendor conversations, documentation reviewed. This is the audit trail so future engineers don't repeat the work.

### 8. Proof of Concept Results

If a prototype was built or benchmarks were run, present findings here. Include performance data, architecture diagrams, code snippets, or links to repos/branches. Use tables for benchmark comparisons.

### 9. Risks and Open Questions

Known risks with the recommended approach, unresolved questions, and assumptions that need validation before or during implementation.

### 10. Estimated Effort

Rough sizing of the recommended approach. Break into logical work chunks where possible. T-shirt sizes or story points are fine -- don't over-precision this.

### 11. Decision and Next Steps

The actual decision (or "pending decision by [person/group]"), and concrete next actions with owners.

### 12. References

Links to external resources consulted during the investigation: documentation, articles, vendor pages, related spikes, repos, API docs. The JIRA/issue links from the title block do NOT need to be repeated here -- this section is for everything else.

## Writing guidelines

When transforming the engineer's rough notes into the final document, follow these principles:

- **Be direct.** Use active voice. "We recommend X" not "It was determined that X might be considered."
- **Be specific.** "Response time increased from 200ms to 1.2s under 500 concurrent connections" beats "Performance degraded significantly."
- **Cut filler.** No "In this document we will discuss..." or "As previously mentioned..." Just state the thing.
- **Use technical language appropriately.** Match the audience. If the team knows what a circuit breaker pattern is, don't explain it. If the product owner will read this, add a one-liner.
- **Tables over paragraphs** for comparisons. If you're comparing 3 solutions across 4 criteria, that's a table, not six paragraphs.
- **Short paragraphs.** Three to five sentences max. Engineers scan; reward scanning.

## Confluence wiki markup format reference

When outputting Confluence format, use this markup:

```
h1. Spike: [Title]

|| Author | [Name] ||
|| Date | [Date] ||
|| Status | Draft ||
|| Related Issues | [PROJ-1234|https://jira.example.com/browse/PROJ-1234]: Summary of the issue |

h2. Problem Statement

[content]

h2. Recommended Solution

[content]

{code:language=java|title=Example}
// code snippet here
{code}

h2. Rationale

[content]

h2. Context and Constraints

[content]

h2. Alternative Solutions Considered

|| Criterion || Option A || Option B || Option C ||
| Performance | Good | Fair | Excellent |
| Complexity | Low | Medium | High |
| Cost | $ | $$ | $ |

h2. Investigation Summary

[content]

h2. Proof of Concept Results

[content]

h2. Risks and Open Questions

* *Risk:* [description] -- *Mitigation:* [mitigation]
* *Open question:* [question]

h2. Estimated Effort

|| Work Item || Estimate ||
| [item] | [size] |

h2. Decision and Next Steps

[content]

h2. References

* [Link text|https://example.com]
```

## Markdown format

Use standard Markdown with a YAML-style metadata block at the top:

```markdown
# Spike: [Title]

| Field | Value |
|-------|-------|
| **Author** | [Name] |
| **Date** | [Date] |
| **Status** | Draft |
| **Related Issues** | [PROJ-1234](https://jira.example.com/browse/PROJ-1234): Summary |

## Problem Statement
...
```

## HTML format

Clean, readable HTML with inline CSS. No external dependencies. Professional but minimal styling -- think internal documentation, not a marketing page.

## Handling missing information

If the engineer doesn't provide information for an optional section, include the section heading with a brief placeholder like "[To be completed]" or "[No alternatives were formally evaluated]". Don't silently omit sections -- the template should be visible so the engineer knows what they skipped and can fill it in later.

For the required inputs (issues, problem, recommendation, rationale), push back and ask. These are non-negotiable for a useful spike document.
