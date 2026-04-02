# spike-note

A Claude skill that produces structured technical spike documents from ticket references, research notes, and other artifacts.

## What it does

When an engineer completes a spike, this skill guides them through documenting the results in a consistent, readable format. It collects inputs (issue references, findings, recommendation, alternatives considered) and produces a professional technical note.

Key design decisions:
- **Recommendation up front** -- no buried lede, no executive summary fluff
- **Issue references in the title block** -- the reader immediately knows what tickets this relates to
- **Confluence wiki markup by default** -- also supports Markdown, HTML, and Word (.docx)
- **Handles incomplete input** -- required fields get pushback; optional sections get placeholders

## Document structure

1. Title block (with issue links)
2. Problem Statement
3. Recommended Solution
4. Rationale
5. Context and Constraints
6. Alternative Solutions Considered
7. Investigation Summary
8. Proof of Concept Results
9. Risks and Open Questions
10. Estimated Effort
11. Decision and Next Steps
12. References

## Installation

Install the `.skill` file from the [releases](../../releases) page, or copy the `spike-note/` directory into your `.claude/skills/` folder.

## License

MIT
