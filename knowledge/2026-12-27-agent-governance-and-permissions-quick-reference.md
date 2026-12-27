# Agent governance and permissions — quick reference

Date: 2026-12-27 UTC. Status: proposed governance guidance; not implemented or benchmarked. Scope: general software, document work, synthetic fixtures and human-supervised read-only defensive review. This reference does not authorize autonomous external security testing or third-party actions.

Derived from [full four-paper synthesis](2026-12-27-agent-reliability-assurance-and-governance.md), §5, §9 and §11, and [P4: From Assistants to Coworkers](https://arxiv.org/abs/2612.27320). Companion reference; does not replace the original research notes.

| Principle | Requirement | Reason / verification |
|---|---|---|
| Capability is not authority | Default-deny actions without explicit, current permission. | Available tools do not grant permission to use them. |
| Enforce least privilege | Restrict credentials, data, destinations and write access outside the model; never bypass a denial. | A model cannot authorize itself or expand a grant. |
| Human approval | Require meaningful approval before consequential writes, communications, deletion or external changes. | Present the actual action and effect; honor denial, expiry and revocation. |
| Isolation and privacy | Keep project and user data separate; protect confidential records and treat retrieved content as untrusted. | Prevent cross-context leakage and untrusted instructions changing authority. |
| Accountability and recovery | Preserve audit records, pause/cancel controls, and recovery options. Stop when a side-effect outcome is unknown; do not blindly retry. | Human owners must be able to inspect, correct and revoke access. |
| Delegation remains bounded | Apply the same authority and oversight constraints to every delegated actor; no delegation may expand permissions. | Coordination is not an authorization mechanism. |

Acceptance: verify controls on harmless local tasks and review actual grants; no consequential change without the required human decision. A Markdown reference is not a runtime control.

Research qualification: P4's Boundary proof of concept is synthetic and does not establish production security. Detailed architecture, results and caveats remain in the full synthesis. No new source review or execution was performed for this compact companion.
