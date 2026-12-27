<!-- pr-lens:begin -->
## PR Lens
- PR Lens generates architectural and data-flow diagrams from PR diffs for visual review.
- Diagrams provide explanatory context only; they never satisfy review, test, or deploy gates, nor evidence_lint.
- Review lanes inspect diagrams beside diffs to catch regressions, wrong names, and stale graphs.
- Never execute PR code to produce diagrams; treat diffs strictly as data.
- Never publish diagrams to an anonymous or public canvas without explicit authorization.
<!-- pr-lens:end -->
