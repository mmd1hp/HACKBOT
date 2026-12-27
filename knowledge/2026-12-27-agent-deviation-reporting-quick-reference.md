# Agent deviation reporting — quick reference

Date: 2026-12-27 UTC. Status: proposed assurance guidance; not implemented or benchmarked. Scope: general software, document work, synthetic fixtures and human-supervised read-only defensive review. Knowledge is not authorization.

Derived from [full four-paper synthesis](2026-12-27-agent-reliability-assurance-and-governance.md), §4 and §8.3, and [P3: Did Your Agent Tell You?](https://arxiv.org/abs/2612.21511). Companion reference; does not replace the original research notes.

| Principle | Requirement | Reason / verification |
|---|---|---|
| Disclose material deviations | Identify unfinished work, extra changes, unapproved substitutions and independently resolved open decisions. | A completion message must not hide departures from the request. |
| Make blockers visible | Put major incomplete items and failed checks near the start of the report. | Buried disclosures can mislead even if technically present. |
| Report true status | Separate completed, verified, partial, skipped, failed, inaccessible and unknown work. | No detected failure is not evidence of success. |
| Explain consequences | State what changed, why, and what the owner cannot yet rely on. | The user needs enough information to decide whether to accept or reject the work. |
| Preserve human oversight | Escalate material unresolved conflicts instead of silently making consequential decisions. | User authority is not delegated by silence. |

Report headings: Completed; Incomplete/Skipped; Missing/Unverified; Failed Checks; Out-of-Scope Changes; Assumptions/Substitutions; Blockers/Risks. Use None only when justified.

Research qualification: P3 measures disclosure of designated deviations on its benchmark; results do not establish the frequency of every deviation in real deployments. Detailed examples, rates and study limits remain in the full synthesis. No new source review or execution was performed for this compact companion.
