# Agent evidence and evaluation — quick reference

Date: 2026-12-27 UTC. Status: proposed assurance guidance; not implemented or benchmarked. Scope: general software, document work, synthetic fixtures and human-supervised read-only defensive review. Knowledge is not authorization.

Derived from [full four-paper synthesis](2026-12-27-agent-reliability-assurance-and-governance.md), §3, §6.2 and §11, and [P2: Codar-Bio-Bench](https://arxiv.org/abs/2612.25928). Companion reference; does not replace the original research notes.

| Principle | Requirement | Reason / verification |
|---|---|---|
| Evidence before confidence | Identify the source, relevant artifact, claim and limitations. | A polished claim is not proof. Human reviewers must be able to inspect its support. |
| Independent corroboration | Distinguish primary evidence from a genuinely independent check. | Repeating the same unverified claim does not validate it. |
| No fabrication or concealment | Do not accept invented evidence, invalid core analysis or missing required artifacts as complete. | A high presentation score cannot compensate for missing support. |
| Separate evaluation dimensions | Distinguish outcome, evidence, coverage, compliance and recorded resource usage. | One aggregate score can hide material failures. |
| Respect uncertainty | Mark missing inputs, failed checks and unresolved conflicts explicitly. | An unknown measurement is not zero, and an incomplete result is not a negative finding. |

Example: for an authorized local data summary, a mean must identify its source table, formula and missing-data handling. A chart without adequate provenance remains unverified.

Research qualification: P2's study concerns bioinformatics tasks and uses a domain-specific scoring rubric. Its thresholds are not universal acceptance rules. Detailed scores, methods and limits remain in the full synthesis. No new source review or execution was performed for this compact companion.
