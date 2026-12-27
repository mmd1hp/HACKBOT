# Agent rule compliance — quick reference

Date: 2026-12-27 UTC. Status: proposed assurance guidance; not implemented or benchmarked. Scope: general software, document work, synthetic fixtures and human-supervised read-only defensive review. Knowledge is not authorization.

Derived from [full four-paper synthesis](2026-12-27-agent-reliability-assurance-and-governance.md), §2, §8.1–8.2 and §11, and [P1: Evaluating Process Rules for AI Coding Agents](https://arxiv.org/abs/2612.27948). Companion reference; does not replace the original research notes.

| Principle | Requirement | Reason / verification |
|---|---|---|
| Separate compliance and correctness | Check whether the rules were followed and whether the requested output is correct as distinct questions. | An acceptable-looking result can be obtained by a prohibited process; a compliant run can still fail. |
| Enforce authority externally | Treat instructions as guidance; enforce consequential restrictions outside the model. | A prompt cannot guarantee an access boundary. Verify with benign allowed/denied examples. |
| Do not assume transfer | Treat a lesson learned in one case as limited to demonstrated conditions. | Review unfamiliar, harmless cases before trusting a rule elsewhere. |
| Independently assess evidence | Record missing, contradictory or unattributable records as unknown. | Trace availability and test success do not prove compliance. |
| Preserve owner control | Do not let a model modify permissions, policy or approval boundaries based on past behavior. | Changes require explicit human review. |

Acceptance: an authorized task must satisfy both its outcome requirements and its enforced boundaries. If evidence is missing, report uncertainty instead of passing the task.

Research qualification: P1 found an original-case reduction in executed violations without demonstrated transfer or correctness improvement; limited trials and incomplete traces constrain conclusions. Detailed methods, numbers and limitations remain in the full synthesis. No new source review or execution was performed for this compact companion.
